#### 构建
```
cmake -GNinja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLLVM_DIR=/home/luofeng/llvm-project/install/  ../
ninja
```
运行
```
./tools/driver/tinylang
```
#### 总结
