```python
import time
import sys
for i in range(20):
    print('\r{0}%'.format(i), end='')
    time.sleep(0.2)
    sys.stdout.flush()
```