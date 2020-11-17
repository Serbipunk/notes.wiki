## final

整类禁用重写

`class Super final {...};`

方法禁用重写

```c++
class Super {
  virtual void some_method() final;
};
```

## 纯虚函数方法

指明不需要定义

```c++
class SomeClass {
  virtual void some_method() = 0;
};
```
