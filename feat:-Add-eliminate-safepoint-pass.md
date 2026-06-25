[feat: Add eliminate safepoint pass](https://github.com/jeandle/jeandle-llvm/pull/75/changes#diff-ef43fd3b19c07cdb5816b113ed04306f564a1d2c164a5f02ad06918a885aaf16)

> **新增 `SafepointElimination` FunctionPass，在不破坏“循环必须可在有限时间到达 safepoint”的前提下，删除冗余的 `jeandle.safepoint_poll`。**

它主要做三类删除：

## 1. 相邻 safepoint 合并

两个 poll 连在一起，中间没有真实副作用，只保留一个。

```cpp
bool collapseAdjacentPolls(BasicBlock &BB) {
  CallInst *Prev = nullptr;

  for (Instruction &I : llvm::make_early_inc_range(BB)) {
    if (isSafepointPoll(I)) {
      auto *Cur = cast<CallInst>(&I);

      if (Prev) {
        CallInst *Victim =
            (hasCoverageMarker(*Prev) && !hasCoverageMarker(*Cur))
                ? Cur
                : Prev;

        CallInst *Survivor = Victim == Prev ? Cur : Prev;
        Victim->eraseFromParent();
        Prev = Survivor;
        continue;
      }

      Prev = Cur;
      continue;
    }

    if (!isAdjacencyTransparent(I))
      Prev = nullptr;
  }
}
```

意思是：

```llvm
call @jeandle.safepoint_poll()
call @jeandle.safepoint_poll()
```

变成：

```llvm
call @jeandle.safepoint_poll()
```

因为第二个 poll 的 deopt state 已经能代表这个程序点，前一个没必要保留。PR 注释里也明确说这是 adjacent poll collapse，类似 C2 的 `SafePointNode::Identity`。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## 2. 循环内 keep-one：只保留一个覆盖循环的 poll

如果某个 safepoint poll 所在 block **dominate loop latch**，说明每次完整迭代都会经过它，那么同一个 loop 里的其他 poll 就是冗余的。

关键代码：

```cpp
bool keepOneLoopPoll(Loop &L, LoopInfo &LI, DominatorTree &DT) {
  BasicBlock *Latch = L.getLoopLatch();
  if (!Latch)
    return false;

  SmallVector<CallInst *> Polls;

  for (BasicBlock *BB : L.blocks()) {
    if (LI.getLoopFor(BB) != &L)
      continue;

    for (Instruction &I : *BB)
      if (isSafepointPoll(I))
        Polls.push_back(cast<CallInst>(&I));
  }

  if (Polls.size() < 2)
    return false;

  CallInst *Keep = nullptr;

  for (bool MarkedOnly : {true, false}) {
    for (BasicBlock *BB = Latch; BB && L.contains(BB);) {
      if (LI.getLoopFor(BB) == &L) {
        for (Instruction &I : llvm::reverse(*BB)) {
          if (isSafepointPoll(I) &&
              (!MarkedOnly || hasCoverageMarker(I))) {
            Keep = cast<CallInst>(&I);
            break;
          }
        }

        if (Keep)
          break;
      }

      auto *IDom = DT.getNode(BB)->getIDom();
      BB = IDom ? IDom->getBlock() : nullptr;
    }

    if (Keep)
      break;
  }

  if (!Keep)
    return false;

  for (CallInst *P : Polls)
    if (P != Keep)
      P->eraseFromParent();

  if (!hasCoverageMarker(*Keep))
    Keep->setMetadata(PollCoverageMD,
                      MDNode::get(Keep->getContext(), {}));

  return true;
}
```

这个优化的判断很关键：

> **不是看到 loop 里有多个 poll 就删，而是必须找到一个 dominate latch 的 poll，证明每轮迭代都会经过它。**

这就保证了线程不会在循环里无限跑而不到 safepoint。PR 注释说这个对应 C2 的 `IdealLoopTree::remove_safepoints(keep_one=true)`。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## 3. 短循环直接删除全部 poll

如果是 innermost loop，并且 SCEV 能证明最大 backedge-taken count 小于预算，比如默认 1000，那么这个循环不会长时间阻塞 safepoint，所以 loop 内 poll 可以全部删掉。

```cpp
bool deleteShortLoopPolls(Loop &L, ScalarEvolution &SE) {
  if (!L.isInnermost())
    return false;

  const auto *MaxC =
      dyn_cast<SCEVConstant>(SE.getConstantMaxBackedgeTakenCount(&L));

  if (!MaxC || MaxC->getAPInt().ugt(SafepointChunkIters))
    return false;

  SmallVector<CallInst *> Polls;

  for (BasicBlock *BB : L.blocks())
    for (Instruction &I : *BB)
      if (isSafepointPoll(I))
        Polls.push_back(cast<CallInst>(&I));

  if (Polls.empty())
    return false;

  for (CallInst *P : Polls)
    P->eraseFromParent();

  SE.forgetLoop(&L);
  return true;
}
```

这里最重要的是 **只处理 innermost loop**。否则外层短循环 × 内层短循环可能组合出很长的无 poll 执行区间。PR 注释里说这是 trip-count-based deletion，类似 C2 strip-mined loop 里的 short-loop collapse。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## Pass 总入口

```cpp
PreservedAnalyses SafepointElimination::run(Function &F,
                                            FunctionAnalysisManager &AM) {
  if (!EnableSafepointElim)
    return PreservedAnalyses::all();

  if (!F.getParent()->getNamedMetadata(
          jeandle::Metadata::JavaMethodCompilation))
    return PreservedAnalyses::all();

  if (F.hasFnAttribute(jeandle::Attribute::LowerPhase))
    return PreservedAnalyses::all();

  bool Changed = false;

  for (BasicBlock &BB : F)
    Changed |= collapseAdjacentPolls(BB);

  auto &LI = AM.getResult<LoopAnalysis>(F);

  ReversePostOrderTraversal<Function *> RPOT(&F);

  if (!containsIrreducibleCFG(RPOT, LI)) {
    auto &DT = AM.getResult<DominatorTreeAnalysis>(F);
    auto &SE = AM.getResult<ScalarEvolutionAnalysis>(F);

    SmallVector<Loop *> Loops(LI.getLoopsInPreorder());

    for (Loop *L : llvm::reverse(Loops)) {
      Changed |= keepOneLoopPoll(*L, LI, DT);
      Changed |= deleteShortLoopPolls(*L, SE);
    }
  }

  if (!Changed)
    return PreservedAnalyses::all();

  PreservedAnalyses PA;
  PA.preserveSet<CFGAnalyses>();
  return PA;
}
```

几个保护条件也很有价值：

* 只处理 Java method compilation module；
* 跳过 lower-phase runtime helper；
* 遇到 irreducible CFG 时，只做 block-local adjacent collapse，不做 loop transform；
* loop 按 innermost-first 处理；
* 只删除 call，不改 CFG，所以保留 CFG analyses。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## Pipeline 位置

它放在 `JavaOperationLower(1)` 之前，因为 pass 是按名字匹配：

```cpp
jeandle.safepoint_poll
```

如果 lower 之后 poll 被展开/内联，就不好识别了。

```cpp
PM.addPass(createModuleToFunctionPassAdaptor(SafepointElimination()));

if (getSafepointCoverageCheck() != SafepointCoverageCheck::Off)
  PM.addPass(createModuleToFunctionPassAdaptor(SafepointCoverageVerifier()));

PM.addPass(createModuleToFunctionPassAdaptor(InsertGCBarriers()));
PM.addPass(JavaOperationLower(1));
```

PR 注释也写明：要在 `JavaOperationLower(1)` 把 safepoint poll inline/lower 掉之前清理冗余 poll。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Jeandle/Pipeline.cpp)][2])

## 面试可以这样讲

> 这个 PR 不是简单粗暴删除 safepoint，而是围绕一个 invariant：每个循环要么有一个 dominate latch 的 poll，保证每轮完整迭代可到 safepoint；要么 SCEV 能证明它是短循环，执行次数在 chunk budget 内。基于这个 invariant，它做了三类优化：相邻 poll 合并、循环内 keep-one 去重、短 innermost loop 删除全部 poll。为了安全，还加了 coverage verifier，检查每个 loop 是否仍然有 dominating poll 或可证明的 trip bound。

[1]: https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp "raw.githubusercontent.com"
[2]: https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Jeandle/Pipeline.cpp "raw.githubusercontent.com"这个 PR 的核心一句话：

> **新增 `SafepointElimination` FunctionPass，在不破坏“循环必须可在有限时间到达 safepoint”的前提下，删除冗余的 `jeandle.safepoint_poll`。**

它主要做三类删除：

## 1. 相邻 safepoint 合并

两个 poll 连在一起，中间没有真实副作用，只保留一个。

```cpp
bool collapseAdjacentPolls(BasicBlock &BB) {
  CallInst *Prev = nullptr;

  for (Instruction &I : llvm::make_early_inc_range(BB)) {
    if (isSafepointPoll(I)) {
      auto *Cur = cast<CallInst>(&I);

      if (Prev) {
        CallInst *Victim =
            (hasCoverageMarker(*Prev) && !hasCoverageMarker(*Cur))
                ? Cur
                : Prev;

        CallInst *Survivor = Victim == Prev ? Cur : Prev;
        Victim->eraseFromParent();
        Prev = Survivor;
        continue;
      }

      Prev = Cur;
      continue;
    }

    if (!isAdjacencyTransparent(I))
      Prev = nullptr;
  }
}
```

意思是：

```llvm
call @jeandle.safepoint_poll()
call @jeandle.safepoint_poll()
```

变成：

```llvm
call @jeandle.safepoint_poll()
```

因为第二个 poll 的 deopt state 已经能代表这个程序点，前一个没必要保留。PR 注释里也明确说这是 adjacent poll collapse，类似 C2 的 `SafePointNode::Identity`。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## 2. 循环内 keep-one：只保留一个覆盖循环的 poll

如果某个 safepoint poll 所在 block **dominate loop latch**，说明每次完整迭代都会经过它，那么同一个 loop 里的其他 poll 就是冗余的。

关键代码：

```cpp
bool keepOneLoopPoll(Loop &L, LoopInfo &LI, DominatorTree &DT) {
  BasicBlock *Latch = L.getLoopLatch();
  if (!Latch)
    return false;

  SmallVector<CallInst *> Polls;

  for (BasicBlock *BB : L.blocks()) {
    if (LI.getLoopFor(BB) != &L)
      continue;

    for (Instruction &I : *BB)
      if (isSafepointPoll(I))
        Polls.push_back(cast<CallInst>(&I));
  }

  if (Polls.size() < 2)
    return false;

  CallInst *Keep = nullptr;

  for (bool MarkedOnly : {true, false}) {
    for (BasicBlock *BB = Latch; BB && L.contains(BB);) {
      if (LI.getLoopFor(BB) == &L) {
        for (Instruction &I : llvm::reverse(*BB)) {
          if (isSafepointPoll(I) &&
              (!MarkedOnly || hasCoverageMarker(I))) {
            Keep = cast<CallInst>(&I);
            break;
          }
        }

        if (Keep)
          break;
      }

      auto *IDom = DT.getNode(BB)->getIDom();
      BB = IDom ? IDom->getBlock() : nullptr;
    }

    if (Keep)
      break;
  }

  if (!Keep)
    return false;

  for (CallInst *P : Polls)
    if (P != Keep)
      P->eraseFromParent();

  if (!hasCoverageMarker(*Keep))
    Keep->setMetadata(PollCoverageMD,
                      MDNode::get(Keep->getContext(), {}));

  return true;
}
```

这个优化的判断很关键：

> **不是看到 loop 里有多个 poll 就删，而是必须找到一个 dominate latch 的 poll，证明每轮迭代都会经过它。**

这就保证了线程不会在循环里无限跑而不到 safepoint。PR 注释说这个对应 C2 的 `IdealLoopTree::remove_safepoints(keep_one=true)`。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## 3. 短循环直接删除全部 poll

如果是 innermost loop，并且 SCEV 能证明最大 backedge-taken count 小于预算，比如默认 1000，那么这个循环不会长时间阻塞 safepoint，所以 loop 内 poll 可以全部删掉。

```cpp
bool deleteShortLoopPolls(Loop &L, ScalarEvolution &SE) {
  if (!L.isInnermost())
    return false;

  const auto *MaxC =
      dyn_cast<SCEVConstant>(SE.getConstantMaxBackedgeTakenCount(&L));

  if (!MaxC || MaxC->getAPInt().ugt(SafepointChunkIters))
    return false;

  SmallVector<CallInst *> Polls;

  for (BasicBlock *BB : L.blocks())
    for (Instruction &I : *BB)
      if (isSafepointPoll(I))
        Polls.push_back(cast<CallInst>(&I));

  if (Polls.empty())
    return false;

  for (CallInst *P : Polls)
    P->eraseFromParent();

  SE.forgetLoop(&L);
  return true;
}
```

这里最重要的是 **只处理 innermost loop**。否则外层短循环 × 内层短循环可能组合出很长的无 poll 执行区间。PR 注释里说这是 trip-count-based deletion，类似 C2 strip-mined loop 里的 short-loop collapse。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## Pass 总入口

```cpp
PreservedAnalyses SafepointElimination::run(Function &F,
                                            FunctionAnalysisManager &AM) {
  if (!EnableSafepointElim)
    return PreservedAnalyses::all();

  if (!F.getParent()->getNamedMetadata(
          jeandle::Metadata::JavaMethodCompilation))
    return PreservedAnalyses::all();

  if (F.hasFnAttribute(jeandle::Attribute::LowerPhase))
    return PreservedAnalyses::all();

  bool Changed = false;

  for (BasicBlock &BB : F)
    Changed |= collapseAdjacentPolls(BB);

  auto &LI = AM.getResult<LoopAnalysis>(F);

  ReversePostOrderTraversal<Function *> RPOT(&F);

  if (!containsIrreducibleCFG(RPOT, LI)) {
    auto &DT = AM.getResult<DominatorTreeAnalysis>(F);
    auto &SE = AM.getResult<ScalarEvolutionAnalysis>(F);

    SmallVector<Loop *> Loops(LI.getLoopsInPreorder());

    for (Loop *L : llvm::reverse(Loops)) {
      Changed |= keepOneLoopPoll(*L, LI, DT);
      Changed |= deleteShortLoopPolls(*L, SE);
    }
  }

  if (!Changed)
    return PreservedAnalyses::all();

  PreservedAnalyses PA;
  PA.preserveSet<CFGAnalyses>();
  return PA;
}
```

几个保护条件也很有价值：

* 只处理 Java method compilation module；
* 跳过 lower-phase runtime helper；
* 遇到 irreducible CFG 时，只做 block-local adjacent collapse，不做 loop transform；
* loop 按 innermost-first 处理；
* 只删除 call，不改 CFG，所以保留 CFG analyses。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp)][1])

## Pipeline 位置

它放在 `JavaOperationLower(1)` 之前，因为 pass 是按名字匹配：

```cpp
jeandle.safepoint_poll
```

如果 lower 之后 poll 被展开/内联，就不好识别了。

```cpp
PM.addPass(createModuleToFunctionPassAdaptor(SafepointElimination()));

if (getSafepointCoverageCheck() != SafepointCoverageCheck::Off)
  PM.addPass(createModuleToFunctionPassAdaptor(SafepointCoverageVerifier()));

PM.addPass(createModuleToFunctionPassAdaptor(InsertGCBarriers()));
PM.addPass(JavaOperationLower(1));
```

PR 注释也写明：要在 `JavaOperationLower(1)` 把 safepoint poll inline/lower 掉之前清理冗余 poll。([[GitHub](https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Jeandle/Pipeline.cpp)][2])

## 面试可以这样讲

> 这个 PR 不是简单粗暴删除 safepoint，而是围绕一个 invariant：每个循环要么有一个 dominate latch 的 poll，保证每轮完整迭代可到 safepoint；要么 SCEV 能证明它是短循环，执行次数在 chunk budget 内。基于这个 invariant，它做了三类优化：相邻 poll 合并、循环内 keep-one 去重、短 innermost loop 删除全部 poll。为了安全，还加了 coverage verifier，检查每个 loop 是否仍然有 dominating poll 或可证明的 trip bound。

[1]: https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Transforms/Jeandle/SafepointElimination.cpp "raw.githubusercontent.com"
[2]: https://raw.githubusercontent.com/eapenzhan/jeandle-llvm/safepoint-elim/llvm/lib/Jeandle/Pipeline.cpp "raw.githubusercontent.com"