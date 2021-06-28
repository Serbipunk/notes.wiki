Python 2.x

```
import hashlib
print hashlib.md5("whatever your string is").hexdigest()
```

Python 3.x

```
import hashlib
print(hashlib.md5("whatever your string is".encode('utf-8')).hexdigest())
```


https://stackoverflow.com/questions/5297448/how-to-get-md5-sum-of-a-string-using-python