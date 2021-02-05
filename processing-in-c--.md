

# windows

CreateProcess()

```c++
BOOL bSuccess=CreateProcess(
    TEXT("C:\\Windows\\notepad.exe"),NULL,NULL,
    NULL,FALSE,NULL,NULL,NULL,&startupInfo,
    &processInformation);
```

# linux

https://stackoverflow.com/questions/5883462/linux-createprocess

fork (<sys/types.h> <unistd.h>)

https://man7.org/linux/man-pages/man2/fork.2.html


execvp()