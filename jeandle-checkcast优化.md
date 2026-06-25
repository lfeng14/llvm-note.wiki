- 原本做法
```
void JeandleAbstractInterpreter::checkcast() {
  // 获取操作数栈栈顶对象（待检查的对象）
  llvm::Value* obj = _jvm->raw_peek().value();

  bool will_link;

  // 从常量池解析 checkcast 的目标类型
  ciKlass* ci_super_klass = _bytecodes.get_klass(will_link);

  // 如果目标类尚未加载，则无法完成类型检查，
  // 进入 uncommon trap，等待解释器完成类加载后重新执行。
  if (!will_link) {
    uncommon_trap(Deoptimization::Reason_unloaded,
                  Deoptimization::Action_reinterpret);
    _block->set(JeandleBasicBlock::always_uncommon_trap);
    return;
  }

  // 获取目标 Klass*
  Klass* super_klass = (Klass*)(ci_super_klass->constant_encoding());

  llvm::PointerType* klass_type =
      llvm::PointerType::get(*_context, llvm::jeandle::AddrSpace::CHeapAddrSpace);

  // 将 Klass* 转换成 LLVM Pointer，作为运行时 checkcast 的参数
  llvm::Value* super_klass_addr = _ir_builder.getInt64((intptr_t)super_klass);
  llvm::Value* super_klass_ptr =
      _ir_builder.CreateIntToPtr(super_klass_addr, klass_type);

  // 调用运行时类型检查：
  // 返回 true  表示 obj 可以转换为目标类型
  // 返回 false 表示类型转换失败
  llvm::CallInst* call =
      call_java_op("jeandle.checkcast", {super_klass_ptr, obj});

  int cur_bci = _bytecodes.cur_bci();

  // checkcast 成功路径
  llvm::BasicBlock* checkcast_pass =
      llvm::BasicBlock::Create(*_context,
                               "bci_" + std::to_string(cur_bci) + "_checkcast_pass",
                               _llvm_func);

  // checkcast 失败路径
  llvm::BasicBlock* checkcast_fail =
      llvm::BasicBlock::Create(*_context,
                               "bci_" + std::to_string(cur_bci) + "_checkcast_fail",
                               _llvm_func);

  // 根据运行时检查结果跳转
  _ir_builder.CreateCondBr(call, checkcast_pass, checkcast_fail);

  // 类型检查失败，抛出 ClassCastException（通过 builtin_throw 实现）
  builtin_throw(Deoptimization::Reason_class_check, checkcast_fail);

  // 类型检查成功，继续执行后续字节码
  _ir_builder.SetInsertPoint(checkcast_pass);
  _block->set_tail_llvm_block(checkcast_pass);
}
```
- 这次优化可以理解成把之前 devirtualization 的思路复用到了普通 type check 上。

	之前的 devirtualization 是：

	```text
	根据 profile 猜 receiver klass
	if (obj.klass == profiled_klass) {
	    直接调用目标方法
	} else {
	    fallback / deopt
	}
	```

	这次的 `checkcast/instanceof` 优化是：

	```text
	根据 profile 猜 receiver klass
	if (obj.klass == profiled_klass) {
	    直接判定 type check 成功
	} else {
	    走原来的完整 checkcast/instanceof helper
	}
	```

	两者关系是：**都基于同一类 receiver type profile，都用 exact klass guard 做快速路径。区别只是 guard 命中后的动作不同。**

	- devirtualization 命中后：把虚调用变成直接调用。
	- type check 优化命中后：跳过完整 subtype check，直接返回成功。
	- devirtualization 的 miss 路径可能 deopt 或 fallback virtual call。
	- 这次 type check 的 miss 路径更保守，不 deopt，仍走原来的完整 subtype check，保证冷门类型和失败 cast 的语义完全不变。

	这次只做 fast-success，不做 fast-fail。也就是说 profile 只用来证明“常见类型一定通过”，不拿 profile miss 当作失败。这样风险低，语义边界清楚，和之前去虚拟优化共享的是“profile + klass guard”这套机制。
- 优化后
```
void JeandleAbstractInterpreter::checkcast() {
  // 获取待检查对象（操作数栈栈顶）
  llvm::Value* obj = _jvm->raw_peek().value();

  bool will_link;

  // 解析 checkcast 目标类型（常量池中的目标 Klass）
  ciKlass* ci_super_klass = _bytecodes.get_klass(will_link);

  // 目标类型尚未解析，回退解释器完成类加载/解析，
  // 然后重新执行当前 checkcast。
  if (!will_link) {
    uncommon_trap(Deoptimization::Reason_unloaded,
                  Deoptimization::Action_reinterpret);
    _block->set(JeandleBasicBlock::always_uncommon_trap);
    return;
  }

  // 获取运行时 Klass*
  Klass* super_klass = (Klass*)(ci_super_klass->constant_encoding());

  llvm::PointerType* klass_type =
      llvm::PointerType::get(*_context, llvm::jeandle::AddrSpace::CHeapAddrSpace);

  llvm::Value* super_klass_addr = _ir_builder.getInt64((intptr_t)super_klass);
  llvm::Value* super_klass_ptr =
      _ir_builder.CreateIntToPtr(super_klass_addr, klass_type);

  int cur_bci = _bytecodes.cur_bci();

  // checkcast 成功后的继续执行路径
  llvm::BasicBlock* checkcast_pass =
      llvm::BasicBlock::Create(*_context,
                               "bci_" + std::to_string(cur_bci) + "_checkcast_pass",
                               _llvm_func);

  JeandleProfile::ReceiverProfile type_profile;

  // 若 Receiver Profile 足够稳定，则生成快速类型检查，
  // 命中热点类型直接通过，避免进入通用 checkcast helper。
  if (select_profiled_type_check_receiver(cur_bci, ci_super_klass, &type_profile)) {

    llvm::BasicBlock* profile_check =
        llvm::BasicBlock::Create(
            *_context,
            "bci_" + std::to_string(cur_bci) + "_checkcast_profile_check",
            _llvm_func);

    // Java 语义规定：
    // checkcast(null) 永远成功，因此 null 直接进入成功路径，
    // 非 null 对象才进行 Profile Fast Path 检查。
    llvm::PointerType* obj_type = llvm::cast<llvm::PointerType>(obj->getType());
    llvm::Value* null_obj = llvm::ConstantPointerNull::get(obj_type);
    llvm::Value* is_null = _ir_builder.CreateICmpEQ(obj, null_obj);
    _ir_builder.CreateCondBr(is_null, checkcast_pass, profile_check);

    _ir_builder.SetInsertPoint(profile_check);

    // 比较对象实际 Klass 是否等于热点 Receiver Klass。
    llvm::Value* klass_match =
        emit_klass_check(obj, type_profile.receiver_klass);

    // Profile Miss 次数（至少为 1）
    uint miss_count =
        type_profile.site_count > type_profile.receiver_count
            ? type_profile.site_count - type_profile.receiver_count
            : 1;

    llvm::BasicBlock* checkcast_slow = nullptr;

    // 命中热点 Receiver：
    //   -> 直接进入成功路径
    // 未命中：
    //   -> 回退到原始 checkcast helper，而不是直接认为类型检查失败。
    emit_profile_guard(klass_match,
                       "profile_checkcast",
                       cur_bci,
                       type_profile.receiver_count,
                       miss_count,
                       &checkcast_slow);

    _ir_builder.CreateBr(checkcast_pass);

    // Slow Path：
    // Profile Miss 不代表 checkcast 失败，
    // 仍然执行完整运行时类型检查，由 helper 决定是否抛出 ClassCastException。
    _ir_builder.SetInsertPoint(checkcast_slow);
    _block->set_tail_llvm_block(checkcast_slow);
  }

  // 通用运行时 checkcast
  llvm::CallInst* call =
      call_java_op("jeandle.checkcast", {super_klass_ptr, obj});

  // checkcast 失败路径
  llvm::BasicBlock* checkcast_fail =
      llvm::BasicBlock::Create(*_context,
                               "bci_" + std::to_string(cur_bci) + "_checkcast_fail",
                               _llvm_func);

  // 根据运行时类型检查结果分支
  _ir_builder.CreateCondBr(call, checkcast_pass, checkcast_fail);

  // checkcast 失败，抛出 ClassCastException
  builtin_throw(Deoptimization::Reason_class_check, checkcast_fail);

  // checkcast 成功，继续执行后续字节码
  _ir_builder.SetInsertPoint(checkcast_pass);
  _block->set_tail_llvm_block(checkcast_pass);
}
```