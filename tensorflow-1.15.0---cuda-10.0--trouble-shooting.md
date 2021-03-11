```
2021-03-11 14:30:09.586697: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcudart.so.10.0'; dlerror: libcudart.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /op
t/hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.586822: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcublas.so.10.0'; dlerror: libcublas.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /op
t/hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.586944: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcufft.so.10.0'; dlerror: libcufft.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /opt/
hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.587063: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcurand.so.10.0'; dlerror: libcurand.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /op
t/hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.587181: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcusolver.so.10.0'; dlerror: libcusolver.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH:
 /opt/hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.587297: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcusparse.so.10.0'; dlerror: libcusparse.so.10.0: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH:
 /opt/hmylibs/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
2021-03-11 14:30:09.587413: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libcudnn.so.7'; dlerror: libcudnn.so.7: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /opt/hmylib
s/image_deformation_lib/:/opt/hmylibs/image_deformation_lib/:
```

cuda 10.1 or 10.2 ，则将10.1 10.2 -(重命名)-> 10.0 可以执行成功。