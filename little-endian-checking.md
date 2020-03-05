小端存储（Little Endian）。字节或半字节的
最低位字节（Lowest Significant Bit，LSB）存放于
内存最低位字节地址上。

```c++
  int n = 1;
  bool little_endian = false;
  if (*(char *)&n == 1)
    little_endian = true;
```