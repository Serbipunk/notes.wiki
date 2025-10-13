```bash
apt-get install zlib1g-dev libffi-dev libbz2-dev
./configure --enable-optimizations --with-system-ffi --with-lto
make -j8
make install
```


recommended 
```
./configure \
  --enable-optimizations \
  --with-lto \
  --with-system-ffi \
  --enable-shared
make -j$(nproc)
sudo make altinstall
```

✅  --with-lto improves CPU-bound code.

✅  --enable-shared lets you use libpython.so for embedding or debugging.

✅  make -j$(nproc) fully uses all cores to shorten build time.




