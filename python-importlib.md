```python
importlib.import_module('numpy')
np_module = importlib.import_module('numpy')
np_abs = getattr(np_module, 'abs')
np_abs
np_abs([3, 5, 6])
np_abs([3, 5, -6])
```