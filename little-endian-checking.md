字节顺序：存储器与内存数据交换方式

https://zh.wikipedia.org/wiki/%E5%AD%97%E8%8A%82%E5%BA%8F

----

小端存储（Little Endian）。字节或半字节的

最低位字节（Lowest Significant Bit，LSB）存放于

内存最低位字节地址上。

```c++
  int n = 1;
  bool little_endian = false;
  if (*(char *)&n == 1)
    little_endian = true;
```




