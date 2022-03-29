## color setting

https://stackoverflow.com/a/63338866

```python
import sys
import logging
import colorlog

logger = logging.getLogger('')
logger.setLevel(logging.DEBUG)

sh = logging.StreamHandler(sys.stdout)
sh.setFormatter(colorlog.ColoredFormatter('%(log_color)s [%(asctime)s] %(levelname)s [%(filename)s.%(funcName)s:%(lineno)d] %(message)s', datefmt='%a, %d %b %Y %H:%M:%S'))
logger.addHandler(sh)

# fh = logging.FileHandler('my_log_info.log')
# fh.setFormatter(logging.Formatter('[%(asctime)s] %(levelname)s [%(filename)s.%(funcName)s:%(lineno)d] %(message)s', datefmt='%a, %d %b %Y %H:%M:%S'))
# logger.addHandler(fh)
```
![](https://i.stack.imgur.com/edeFh.png)

问题：会出2行log。。。

## reference 

[cnblogs chs tutorial](https://www.cnblogs.com/liujiacai/p/7804848.html)

stdout setting  

https://stackoverflow.com/a/14058475

```python
logger = logging.getLogger()
logger.setLevel(logging.DEBUG)

handler = logging.StreamHandler(sys.stdout)
handler.setLevel(logging.DEBUG)
formatter = logging.Formatter('%(asctime)s - %(name)s - %(filename)s - %(lineno)d - %(levelname)s - %(message)s')
handler.setFormatter(formatter)
logger.addHandler(handler)
```


basic usage:

```python
import logging
logger = logging.getLogger(__name__)
logger.setLevel(level = logging.INFO)
handler = logging.FileHandler("log.txt")
handler.setLevel(logging.INFO)
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
handler.setFormatter(formatter)
logger.addHandler(handler)

logger.info("Start print log")
logger.debug("Do something")
logger.warning("Something maybe fail.")
logger.info("Finish")
```

```python
import logging
logger = logging.getLogger(__name__)
logger.setLevel(level = logging.INFO)
handler = logging.FileHandler("log.txt")
handler.setLevel(logging.INFO)
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
handler.setFormatter(formatter)

console = logging.StreamHandler()
console.setLevel(logging.INFO)

logger.addHandler(handler)
logger.addHandler(console)

logger.info("Start print log")
logger.debug("Do something")
logger.warning("Something maybe fail.")
logger.info("Finish")
```

## logging.getLogger

```python
In [4]: print(logging.getLogger.__doc__)

    Return a logger with the specified name, creating it if necessary.

    If no name is specified, return the root logger.
```


## 在调用层定义一个具有特定命名的logger，由被调层使用上层配置进行输出

invoker.py

```python
import logging
from logging.handlers import RotatingFileHandler


logger = logging.getLogger('okra_slave')
logger.setLevel(level = logging.DEBUG)
# define a RotatingFileHandler to hold $backupCount amount of logging files, whose size is $maxBytes
rHandler = RotatingFileHandler("log-2.txt", maxBytes = 10*1024*1024, backupCount = 10)

rHandler.setLevel(logging.DEBUG)
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
rHandler.setFormatter(formatter)

console = logging.StreamHandler()
console.setLevel(logging.DEBUG)
console.setFormatter(formatter)

logger.addHandler(rHandler)
logger.addHandler(console)


from sub_module import make_some_noise

make_some_noise()
```


sub_module.py

```python
import logging

logger = logging.getLogger("okra_slave")


def make_some_noise():
        logger.info("Start print log")
        logger.debug("Do something")
        logger.warning("Something maybe fail.")
        logger.info("Finish")
```