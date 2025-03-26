#### 现象
```
cat ../examples/Gcd.mod
MODULE Gcd;

PROCEDURE GCD(a, b: INTEGER) : INTEGER;
VAR t: INTEGER;
BEGIN
  IF b = 0 THEN
    RETURN a;
  END;
  WHILE b # 0 DO
    t := a MOD b;
    a := b;
    b := t;
  END;
  RETURN a;
END GCD;

END Gcd.
```
构建
```
cmake -GNinja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLLVM_DIR=/home/luofeng/llvm-project/install/  ../
ninja
```
运行
```
# emit ir
./tools/driver/tinylang -filetype=asm ../examples/Gcd.mod -emit-llvm -o Gcd.ll

# emit obj
./tools/driver/tinylang -filetype=obj ../examples/Gcd.mod -o Gcd.o
 clang ../examples/callgcd.c Gcd.o -o gcd
./gcd
gcd(25, 20) = 5
gcd(3, 5) = 1
gcd(21, 28) = 7
```


#### 总结
-
-
-
