+++
date = '2026-11-07'
title = "C++ CRTP"
categories = ['software-engineering']
tags = ['cpp']
+++


CRTP: curious recurring template pattern

提供静态多态，减少虚函数开销

类似 Mixin

```cpp
template<class Z>
class Y {};

class X : public Y<X> {};
```

```cpp
template <typename Derived>
class Base {
public:
    void interface() {
        static_cast<Derived*>(this)->impl();
    }
};

class Derived : public Base<Derived> {
public:
    void impl() { /* 具体实现 */ }
};
```

see: <https://en.cppreference.com/cpp/language/crtp>

for c++23, use **显式对象形参（Explicit Object Parameters，俗称“推导 `this`”或 Deducing `this`）**
