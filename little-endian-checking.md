```c++
  int n = 1;
  bool little_endian = false;
  if (*(char *)&n == 1)
    little_endian = true;
```