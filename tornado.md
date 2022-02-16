## trouble shooting

### module 'tornado.web' has no attribute 'asynchronous'

https://github.com/scrapinghub/splash/issues/887

Simply you need to uninstall nbconvert and tornado

```
pip uninstall tornado
pip uninstall nbconvert
```

After that re-install nbconvert==5.3.1 and tornado version 4.2

```
pip install nbconvert==5.3.1
pip install tornado==4.2
```

