## thread and unique_ptr

可移动不可复制

传入非赋值复制参数
```c++
std::thread t(func, w, std::ref(data));
```

传入类函数
```c++
std::thread t(&X::fuc, &my_x, number)
```

传入类做参数
```
std::unique_ptr<object> p(new object);
std::thread t(func, std::move(p));
```