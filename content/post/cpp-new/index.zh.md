
## 基本用法

new开辟一个内存空间，返回指针

## placement new-expression（定位 new 表达式）

new (placement-args) type-id (initializer);

```cpp
new (&data_) T(t);
```

- new：开始 new-expression。
- (&data_)：placement 参数；这里传入 data_ 的地址，指定对象放在哪里。
- T：要构造的类型，若在模板里通常是模板类型参数。
- (t)：用 t 直接初始化 T 对象，也就是调用相应的构造函数。

 它和普通的 new T(t) 使用相同的 new-expression 语法；区别是 placement 形式指定了存放位置，通常不会分配新内存。
