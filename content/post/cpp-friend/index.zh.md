+++
date = '2026-11-20'
title = "C++ friend关键词"
categories = ['software-engineering']
tags = ['cpp']
+++

## 友元

允许指定的函数或类访问当前类的 private、protected 成员，但不会给当前类添加成员或建立继承关系。

友元权限是单向、不传递、不继承的：A 授权 B，不代表 B 授权 A，也不代表 B 的朋友或派生类获得同样权限
