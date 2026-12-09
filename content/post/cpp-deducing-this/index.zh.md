+++
date = '2026-11-18'
title = "C++ Deducing this"
categories = ['software-engineering']
tags = ['cpp', 'cpp23']
+++

cpp23

```cpp
struct Base {
    void interface(this auto&& self) {
        self.impl(); // 直接调用派生类方法，无需 static_cast
    }
};

struct Derived : Base {
    void impl() { /* 具体实现 */ }
};
```
