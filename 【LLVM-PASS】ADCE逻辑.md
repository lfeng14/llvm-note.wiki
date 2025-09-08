
与普通死代码消除的区别
普通死代码消除通常只删除从未被使用的指令（如未被引用的临时变量）；
ADCE 还会删除虽被使用但最终不影响程序输出的代码（如仅在死循环中使用的变量）。
主要逻辑：
1、标记必然走到的BB块: 根据phi、terminator
  1、entry必然走到2
  2、顺藤摸瓜：entry.terminator是无条件(br ret)，则后继BB块也是必然走到
  
  
int main() {
  int a;
  if (a) {
    goto A;
  } else {
    ;
  }
A:
  return 0;
}

; Function Attrs: noinline nounwind optnone uwtable
define dso_local i32 @main() #0 {
  %1 = alloca i32, align 4
  %2 = alloca i32, align 4
  store i32 0, i32* %1, align 4
  %3 = load i32, i32* %2, align 4
  %4 = icmp ne i32 %3, 0
  br i1 %4, label %5, label %6

5:                                                ; preds = %0
  br label %8

6:                                                ; preds = %0
  br label %7

7:                                                ; preds = %6
  br label %8

8:                                                ; preds = %7, %5
  ret i32 0
}


DOM TREE