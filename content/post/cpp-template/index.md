+++
date = '2026-04-09T15:11:35+08:00'
title = 'CppTemplate'
categories = ['software-engineering']
tags = ['cpp']
+++

连续两个 template<...> 通常用于在类外定义类模板的成员模板：一层对应类，一层对应成员函数。

## 避免嵌套

应当避免反复对模板函数进行嵌套

## 显式对象参数

函数修饰词需写在参数

比如，用 this Self const& 表达 const，不能再加尾部 const

```cpp
  template <typename Self>
  bool contains(this Self const& self, Self::const_reference e);
```

```cpp
  //错误写法
  template <typename Self> bool contains(const_reference<Self> e) const;
```

显式对象成员函数里没有隐式的 this 指针，访问容器都通过 self

## auto 与 模板self

### 1. `Self` 和 `auto`：这里主要是有没有给类型起名字

```cpp
decltype(auto) first(this auto&& self);
```

 等价于：

```cpp
template <typename Self>
decltype(auto) first(this Self&& self);
```

 都是函数模板。显式写 `Self`，方便在其他参数、返回类型或约束里引用它：

```cpp
template <typename Self>
void append(this Self& self, typename Self::value_type value);
```

 这里需要表达“`value` 的类型是当前容器的元素类型”，所以给对象类型起名 `Self` 比较直接。

 `first()` 不需要在签名其他地方引用这个类型，就可以简写为 `auto`。

### 2. & 和 &&：决定接收什么对象

 这里的 `Self&&` / `auto&&` 是转发引用，不是只接收右值的普通右值引用。

| 调用对象 | this Self& self | this Self&& self |
| --------------- | --------------- | --------------- |
| 可变左值 list | 能绑定 | 能绑定 |
| 可变左值 list | 能绑定 | 能绑定 |
| const 左值 constList | 能绑定，Self 含 const | 能绑定，Self 推导为 const 左值引用 |
| 临时对象 List<int>{} | 不能绑定 | 能绑定 |

 这里只说参数能否绑定；例如 const 对象能绑定到 `append` 的参数，但函数体里的 `push_back` 仍然无法通过编译。

 所以我前面的 `append(this Self& ...)` 顺带禁止了对临时容器调用 `append`。这不是 mixin 所必需的，而是一个额外的接口选择。

### 3. && 不会自动把元素变成右值

 你原来的：

```cpp
decltype(auto) first(this auto&& self) {
  // ...
  return *self.Base::begin();
}
```

 即使接收的是右值容器，`self` 这个具名表达式仍然是左值；对于普通容器，这里仍返回元素的左值引用，不会自动移动元素。

 因此：

```cpp
auto& x = List<int>{}.first();
```

 即使容器非空、调用成功，整条语句结束后临时容器被销毁，x 也会悬空。

## 别名模板

```cpp
template <typename T>
using ValueOf = typename T::value_type;

template <typename Self>
void append(this Self& self, ValueOf<Self> value);
```

简化:

```cpp
void append(this auto& self, auto&& value) {
  self.push_back(std::forward<decltype(value)>(value));
}
```
