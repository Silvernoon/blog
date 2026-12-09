+++
date = '2025-10-20'
title = 'CppOperator'
categories = ['software-engineering']
tags = ['cpp']
+++

## 用户定义字面量运算符

定义了字面量后面加上某些字符时要做什么。

这种运算符必须声明（定义）于命名空间或全局域内。

### operator""s

标准库中有两种用法

```cpp
using namespace std::string_literals;
using namespace std::chrono_literals;

auto text = "hello"s;  // std::string，不是字符数组
auto time = 3s;        // std::chrono::seconds，表示 3 秒
```

### operator""sv

```cpp
#include <string>
#include <string_view>

using namespace std::string_literals;
using namespace std::string_view_literals;

auto a = "hello";    // const char*
auto b = "hello"s;   // std::string：拥有自己的字符串内容
auto c = "hello"sv;  // std::string_view：只引用字符，不复制
```

字面量运算符直接收到指针和长度，不用扫描字符串

```cpp
using namespace std::string_view_literals;

auto a = "he\0llo"sv;                      // size() == 6
auto b = std::string_view{"he\0llo"};       // size() == 2
auto c = std::string_view{"he\0llo", 6};    // size() == 6，和 a 一样
```

## 类型转换运算符声明

### operator bool()

让一个对象可以转换成 bool，比如用在 if 里。

```cpp
explicit operator bool() const;
```

- `operator bool()`：定义这个对象在什么情况下算 true 或 false。bool 已经写在运算符名称里，所以前面不再写返回类型。
- `explicit`：禁止普通的隐式转换，但 if、while 等直接需要判断真假的场合仍然可以用。
- `const`：这个成员函数可以在 const 对象上调用。
末尾的 ;：这里只声明了函数，具体怎么判断要看函数的定义。

```cpp
struct Handle {
    int fd = -1;

    explicit operator bool() const {
        return fd >= 0;
    }
};

Handle h{3};
if (h) { /* 句柄有效 */ }              // OK：条件判断
bool a = static_cast<bool>(h);       // OK：显式转换
// bool b = h;                       // 编译错误：普通隐式转换，不加explicit则成立
```
