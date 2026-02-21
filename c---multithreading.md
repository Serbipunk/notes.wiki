
## variable specifier

### alignas

```
struct alignas(64) ThreadData {
    int value;
    // 剩余60字节自动填充，不会与其他数据共享缓存行
};
```


