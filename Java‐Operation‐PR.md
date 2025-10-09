- 测试用例添加noinline属性
  - **已增加**
- 是否保留F.removeDeadConstantUsers(); 
  - **保留**
  - 示例：测试用例：llvm/test/Transforms/Inline/always-inline.ll
    ```
    define internal void @inner9b(i64 %b) alwaysinline {
        entry:
        ret void
    }
    define void @outer9() {
        entry:
        %sink = alloca i1
        %cmp = icmp eq i64 ptrtoint (ptr @inner9a to i64), ptrtoint(ptr @dummy9 to i64)
        store volatile i1 %cmp, ptr %sink
        call void @inner9a(i1 false)

        call void @inner9b(i64 ptrtoint (ptr @inner9b to i64))

        ret void
    }
    ```
  - removeDeadConstantUsers执行时会删除中间常量值(i64 ptrtoint (ptr @inner9b to i64))  
  - 影响：isDefTriviallyDead函数的判断：inner9b.users()是否为空，将决定是否删除inner9b函数。

- 删除函数前 是否需要 判断: F.isDefTriviallyDead()
  - **不保留**
  - isDefTriviallyDead函数实现: 当函数类型是ExternalLinkage，第一个卫语句就返回，导致指定phase函数 无法删除。
  ```
  bool Function::isDefTriviallyDead() const {
  // Check the linkage
  if (!hasLinkOnceLinkage() && !hasLocalLinkage() &&
      !hasAvailableExternallyLinkage())
    return false;
    
  // Check if the function is used by anything other than a blockaddress.
  for (const User *U : users())
    if (!isa<BlockAddress>(U))
      return false;
  return true;
  }
  ```
  - JDK处理的函数类型是ExternalLinkage，但又要支持内联后删除
  - 函数链接类型：
  ```
    enum LinkageTypes {
    ExternalLinkage = 0,///< Externally visible function  默认函数类型
    AvailableExternallyLinkage, ///< Available for inspection, not emission.
    LinkOnceAnyLinkage, ///< Keep one copy of function when linking (inline)
    LinkOnceODRLinkage, ///< Same, but only replaced by something equivalent.
    WeakAnyLinkage,     ///< Keep one copy of named function when linking (weak)
    WeakODRLinkage,     ///< Same, but only replaced by something equivalent.
    AppendingLinkage,   ///< Special purpose, only applies to global arrays
    InternalLinkage,    ///< Rename collisions when linking (static functions).  Static 函数类型
    PrivateLinkage,     ///< Like Internal, but omit from symbol table.
    ExternalWeakLinkage,///< ExternalWeak linkage description.
    CommonLinkage       ///< Tentative definitions.
    };
  ```
  - 通常函数是external，下面标记的dso_local依旧是 external，只是在external符号上加 "禁止抢占" 标记；static类型函数是internal;
  ```
  ; Function Attrs: alwaysinline mustprogress nounwind uwtable vscale_range(1,16)
  define internal noundef i32 @_ZL9add_consti(i32 noundef %0) #0 {
    %2 = alloca i32, align 4
    ret i32 %6
  }

  ; Function Attrs: mustprogress noinline nounwind optnone uwtable vscale_range(1,16)
  define dso_local void @_Z4funcv() #1 {
    ret void
  }
  ```
- comdat函数是否需要考虑
  - **不保留**
  - 链接阶段，用于处理不同文件同名符号场景。
  - a.cpp 和 b.cpp 对应的 LLVM IR 中都创建了一个 key 为 _Z5hellov 的 COMDAT，并且 a.cpp 中定义的函数 hello 属于 a.cpp 中的 _Z5hellov COMDAT，b.cpp 中定义的函数 hello 属于 b.cpp 中的 _Z5hellov COMDAT。在链接时，对于 a.cpp 和 b.cpp 中的 _Z5hellov COMDAT，链接器会任意选择其中一个 _Z5hellov COMDAT 保留，并丢弃另外的 _Z5hellov COMDAT。假设链接器选择保留 a.cpp 的 _Z5hellov COMDAT，那么会丢弃掉 b.cpp 的 _Z5hellov COMDAT，b.cpp 的 _Z5hellov COMDAT 中的函数 hello 也就会被丢弃。
    ```
    inline const char* hello() { return "Hello,World!"; }
    void foo() { printf("%s: %s\n", __FILE__, hello()); }
    int main() {
    return 0;
    }
    
    //--- b.cpp
    inline const char* hello() { return "Hello,World!"; }
    void bar() { printf("%s: %s\n", __FILE__, hello()); }
    
    // clang a.cpp b.cpp -o a.out
    ```
  - 根据 https://llvm.org/docs/LangRef.html#comdats
    ```
    Comdat IR provides access to object file COMDAT/section group functionality which represents interrelated sections.
    Comdats have a name which represents the COMDAT key and a selection kind to provide input on how the linker deduplicates comdats with the same key in two different object files. A comdat must be included or omitted as a unit. Discarding the whole comdat is allowed but discarding a subset is not.
    A global object may be a member of at most one comdat.
    For selection kinds other than nodeduplicate, only one of the duplicate comdats may be retained by the linker and the members of the remaining comdats must be discarded.
    For selection kind any, the linker may choose any COMDAT key, the choice is arbitrary.
    ```

  - 删除COMDAT函数时，必须判断其所属的整个COMDAT组是否完全无引用（全dead）：由于链接器仅允许对COMDAT组进行“整体保留”或“整体删除”的操作，只要组内存在任一活跃符号，整个组就必须保留，否则链接阶段会出现COMDAT折叠失败或多重定义的错误。
  - [Learn COMDAT with inline functions](https://enna1.github.io/post/learn-comdat-with-inline-functions/)
  ![image](/uploads/c8c65b97-ec95-47d2-affb-1efda9100058/1758853449097.png '1758853449097.png')
  - JIT 编译器无需考虑：C1/C2 仅在单个字节码内优化，不合并多个.class为目标文件，无链接器参与过程；
  - 补充模板函数示例：模板函数会生成带 COMDAT 属性的函数（如add<int>()对应_Z3addIiET_S0_S0_，add<float>()对应_Z3addIfET_S0_S0_），同模板不同类型实例归为不同COMDAT组；
  ```
  template<typename T>
  __attribute__((always_inline))
  T add(T a, T b) { return a + b; }


  template<typename T>
  T sub(T a, T b) { return a + b; }

  int x = add<int>(1, 2);
  int y = add<int>(2,3);
  float z = add<float>(3.0, 4.0);
  int k = sub<int>(1,2);
  float i = sub<float>(3.0, 4.0);
  ```
  模板函数IR，add、sub被标记为comdat函数, 其中_Z3addIiET_S0_S0_、 _Z3addIfET_S0_S0_为不同组；
  ```
  $_Z3addIiET_S0_S0_ = comdat any

  $_Z3addIfET_S0_S0_ = comdat any

  $_Z3subIiET_S0_S0_ = comdat any

  $_Z3subIfET_S0_S0_ = comdat any

  ; Function Attrs: mustprogress noinline nounwind optnone uwtable vscale_range(1,16)
  define linkonce_odr dso_local noundef i32 @_Z3addIiET_S0_S0_(i32 noundef %0, i32 noundef %1) #1 comdat {
    %3 = alloca i32, align 4
    %4 = alloca i32, align 4
    store i32 %0, ptr %3, align 4
    store i32 %1, ptr %4, align 4
    %5 = load i32, ptr %3, align 4
    %6 = load i32, ptr %4, align 4
    %7 = add nsw i32 %5, %6
    ret i32 %7
  }

  ; Function Attrs: mustprogress noinline nounwind optnone uwtable vscale_range(1,16)
  define linkonce_odr dso_local noundef float @_Z3addIfET_S0_S0_(float noundef %0, float noundef %1) #1 comdat {
    %3 = alloca float, align 4
    %4 = alloca float, align 4
    store float %0, ptr %3, align 4
    store float %1, ptr %4, align 4
    %5 = load float, ptr %3, align 4
    %6 = load float, ptr %4, align 4
    %7 = fadd contract float %5, %6
    ret float %7
  }
  
  ; Function Attrs: mustprogress noinline nounwind optnone uwtable vscale_range(1,16)
  define linkonce_odr dso_local noundef i32 @_Z3subIiET_S0_S0_(i32 noundef %0, i32 noundef %1) #1 comdat {
    %3 = alloca i32, align 4
    %4 = alloca i32, align 4
    store i32 %0, ptr %3, align 4
    store i32 %1, ptr %4, align 4
    %5 = load i32, ptr %3, align 4
    %6 = load i32, ptr %4, align 4
    %7 = add nsw i32 %5, %6
    ret i32 %7
  }

  ; Function Attrs: mustprogress noinline nounwind optnone uwtable vscale_range(1,16)
  define linkonce_odr dso_local noundef float @_Z3subIfET_S0_S0_(float noundef %0, float noundef %1) #1 comdat {
    %3 = alloca float, align 4
    %4 = alloca float, align 4
    store float %0, ptr %3, align 4
    store float %1, ptr %4, align 4
    %5 = load float, ptr %3, align 4
    %6 = load float, ptr %4, align 4
    %7 = fadd contract float %5, %6
    ret float %7
  }
  ```
- 初始化InlineFunctionInfo IFI()，是否需要GetAssumptionCache、ProfileSummaryAnalysis ？
  - **保留参数**，AssumptionCache 内联时会将被调用函数的恒真条件复制到调用者中，这有助于死代码消除、常量折叠与属性推断。
  - **保留参数**，ProfileSummaryAnalysis 会将前端生成的 .profdata 文件解析为 Module 级元数据，并将其缓存为「函数冷热状态、基本块（BB）执行次数、调用边权重」等信息；需确认这部分信息是从哪里获取，反馈优化先采集生成.profdata；建议保留这部分保留这部分逻辑。
- inlineFunction函数4个入参确认
  ```
  inline函数入参含义：
  InlineFunction(
  CallBase &CB, // 要内联的调用指令
  InlineFunctionInfo &IFI, // 内联过程的信息/状态记录
  bool MergeAttributes = false, // 是否合并调用者与被调用者的属性
  AAResults *CalleeAAR = nullptr,// 被调用者的别名分析结果（用于优化）
  bool InsertLifetime = false, // 是否插入变量生命周期标记（辅助内存优化）
  )
  ```
  - MergeAttributes是否需要设置为true ? (合并调用者与被调用者的属性) 属性冲突如何解决 ?
    - **设置True**
    - llvm内部大部分调用场景会将该参数设置为true
    - 仅处理系统属性，不处理 开发者自定义的函数属性（如 "lower-phase"="0"）
    - setAND<Attr>：表示 caller 和 callee 都必须具备该属性，结果才保留。
    - setOR<Attr>：表示只要 caller 或 callee 有一个具备该属性，结果就保留。
    
    - 验证结果：
        ```
        ; Caller has:
        attributes #0 = { "lower-phase"="1" }

        ; Callee has:
        attributes #1 = { "lower-phase"="0" }
        ```
        内联后：
        ```
  		; Resulting caller still has:
        attributes #0 = { "lower-phase"="1" }
        ```
    - 源码：
    ```
      if (MergeAttributes)
      AttributeFuncs::mergeAttributesForInlining(*Caller, *CalledFunc);
  
      static inline void mergeFnAttrs(Function &Caller,
                                  const Function &Callee) {
      setAND<LessPreciseFPMADAttr>(Caller, Callee);
      setAND<NoInfsFPMathAttr>(Caller, Callee);
      setAND<NoNansFPMathAttr>(Caller, Callee);
      setAND<ApproxFuncFPMathAttr>(Caller, Callee);
      setAND<NoSignedZerosFPMathAttr>(Caller, Callee);
      setAND<UnsafeFPMathAttr>(Caller, Callee);
      setOR<NoImplicitFloatAttr>(Caller, Callee);
      setOR<NoJumpTablesAttr>(Caller, Callee);
      setOR<ProfileSampleAccurateAttr>(Caller, Callee);
      setOR<SpeculativeLoadHardeningAttr>(Caller, Callee);
      adjustCallerSSPLevel(Caller, Callee);
      adjustCallerStackProbes(Caller, Callee);
      adjustCallerStackProbeSize(Caller, Callee);
      adjustMinLegalVectorWidth(Caller, Callee);
      adjustNullPointerValidAttr(Caller, Callee);
      setAND<MustProgressAttr>(Caller, Callee);
      }
    ```
  - 别名分析结果(Alias Analysis)是否需要传 ？
    - **保留** 
    - 别名分析的作用：内联时通过AA，给内存访问添加 alias.scope / noalias数据，消除冗余内存加载；
    - llvm中大部分场景会传入别名分析，内联时可以通过AA为内存访问添加alias.scope/noalias元数据，让后续优化更激进地消除冗余内存访问。
    - llvm也有不传别名分析参数时候，因为内联函数比较确定，没内存访问
    ![image](/uploads/3c0df242-ff5c-44f0-aa0d-125a25e72e16/1758958353052.png '1758958353052.png')
  - 是否插入变量生命周期标记（辅助内存优化）？
    - **设置为true**
    - 给被内联函数里的static alloca补插 llvm.lifetime.start/llvm.lifetime.end，并把作用域绑定到 caller 的当前基本块  