- 概念介绍
  - 支配集
  - 回边
- 功能
  - 用更简单的指令替换原来的计算方式。
  - 减少归纳变量的数目，降低寄存器压力。
  - 归纳变量替换，使变量和循环索引之间的关系变得明确，便于其他优化分析（如依赖性分析）
源码：llvm\lib\Transforms\Scalar\IndVarSimplify.cpp

- 代码示例
  ```
	   cat test.c
	int func() {
	   int x = 0;
	   for (int i = 1; i <= 2000;++i) {
		  x += 3;
	   }
	  return x;
	}

  ```
- 优化效果
  ```
	  opt test.ll -indvars -S -print-after=indvars -print-before=indvars  -O2
	*** IR Dump Before Induction Variable Simplification ***
	; Preheader:
	  br label %1

	; Loop:
	1:                                                ; preds = %3, %0
	  %.04 = phi i32 [ 0, %0 ], [ %4, %3 ]
	  %.0 = phi i32 [ 1, %0 ], [ %5, %3 ]
	  %2 = icmp sle i32 %.0, 2000
	  br i1 %2, label %3, label %6

	3:                                                ; preds = %1
	  %4 = add nsw i32 %.04, 3
	  %5 = add nsw i32 %.0, 1
	  br label %1, !llvm.loop !2

	; Exit blocks
	6:                                                ; preds = %1
	  %.04.lcssa = phi i32 [ %.04, %1 ]
	  ret i32 %.04.lcssa
	*** IR Dump After Induction Variable Simplification ***
	; Preheader:
	  br label %1

	; Loop:
	1:                                                ; preds = %2, %0
	  br i1 false, label %2, label %3

	2:                                                ; preds = %1
	  br label %1, !llvm.loop !2

	; Exit blocks
	3:                                                ; preds = %1
	  ret i32 6000
	; ModuleID = 'test.ll'
	source_filename = "test.c"
	target datalayout = "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-f80:128-n8:16:32:64-S128"
	target triple = "x86_64-unknown-linux-gnu"

	; Function Attrs: noinline norecurse nounwind readnone uwtable willreturn
	define dso_local i32 @func() local_unnamed_addr #0 {
	  ret i32 6000
	}

  ```
- llvm debug版本打印Pass信息
  ```
  clang test.c -O2 -mllvm -debug-only=indvars -o xx
  ```
- 参考
- https://heapdump.cn/article/4137887