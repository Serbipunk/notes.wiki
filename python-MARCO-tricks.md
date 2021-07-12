## userprofile

```python
import os
os.path.expanduser("~")
```


```python
if os.environ["path"].find(dll_folder_path) == -1:
    os.environ["path"] = "{};{}".format(dll_folder_path, os.environ["path"])
```