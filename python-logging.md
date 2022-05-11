## problem

```
0b4f6b62.png
SKU__662285580299__0__4__0.9344.png
Traceback (most recent call last):
  File "main.py", line 601, in <module>
  File "main.py", line 492, in process_sort_and_refined
  File "/home/tengbq/anaconda3/envs/py36/lib/python3.6/site-packages/eshop_im_pipeline/task_functions/ColorTools/ClothColorAnalyzer.py", line 26, in __init__
  File "/home/tengbq/anaconda3/envs/py36/lib/python3.6/site-packages/eshop_im_pipeline/TaskBaseClass.py", line 32, in get_new_task_logger
  File "/home/tengbq/anaconda3/envs/py36/lib/python3.6/logging/__init__.py", line 1032, in __init__
  File "/home/tengbq/anaconda3/envs/py36/lib/python3.6/logging/__init__.py", line 1061, in _open
OSError: [Errno 24] Too many open files: '/data2/dataset/ss_eshop_im_dataset/aichuanda_dataflow/220425_taobao_ims_pipeline/demo/Eshop_Ims_Process_v1/task_log/im_color_analyzer/2022-05-11-16/7107.log'
```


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