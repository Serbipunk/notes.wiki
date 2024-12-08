## install

https://pip.pypa.io/en/stable/installing/

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
./python get-pip.py
./python -m pip install numpy
```

-----

## install -e

https://github.com/open-mmlab/mmsegmentation/blob/main/docs/en/get_started.md#installation

```bash
pip install -v -e .
# '-v' means verbose, or more output
# '-e' means installing a project in editable mode,
# thus any local modifications made to the code will take effect without reinstallation.
```

-----

## build c++ package error

`pip install --upgrade setuptools wheel ninja`


-----

## module ctypes

`sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev`

https://stackoverflow.com/questions/41328451/ssl-module-in-python-is-not-available-when-installing-package-with-pip3

## module ssl

### linux

`apt-get install libffi-dev`

https://bugs.python.org/issue30090

### windows

install openssl

https://blog.csdn.net/sinat_39808950/article/details/92849441

https://slproweb.com/products/Win32OpenSSL.html



## jupyter-notebook

`pip install jupyterlab`


## pip command list

* install                     Install packages.
* download                    Download packages.  下载whl？
* uninstall                   Uninstall packages.
* freeze                      Output installed packages in requirements format.  输出？
* list                        List installed packages.  已有
* show                        Show information about installed packages.  已装
* check                       Verify installed packages have compatible dependencies.  是否满足安装
* config                      Manage local and global configuration.   本文件夹、全局配置
* search                      Search PyPI for packages.    查找远程源
* cache                       Inspect and manage pip's wheel cache.  检查并pip
* wheel                       Build wheels from your requirements.  从你的requrements中构建wheels
* hash                        Compute hashes of package archives.  计算包的摘要值
* completion                  A helper command used for command completion.  自动补全？
* debug                       Show information useful for debugging.  打开debugging的信息
* help                        Show help for commands.  

## pip list -o

```
baimr@ubuntu:~$ /home/tengbq/anaconda3/envs/posewithstyle/bin/python -m pip list -o
Package           Version         Latest    Type
----------------- --------------- --------- -----
certifi           2021.5.30       2022.6.15 wheel
numpy             1.19.2          1.19.5    wheel
opencv-python     4.5.5.62        4.6.0.66  wheel
Pillow            8.3.1           8.4.0     wheel
pip               21.2.2          21.3.1    wheel
pytz              2021.3          2022.1    wheel
setuptools        58.0.4          59.6.0    wheel
torch             1.9.0           1.10.2    wheel
torchaudio        0.9.0a0+33b2469 0.10.1    wheel
torchvision       0.10.0          0.11.2    wheel
tqdm              4.62.3          4.64.0    wheel
typing-extensions 3.10.0.2        4.1.1     wheel
```

## py 27 install opencv

`pip2 install opencv-python==4.2.0.32`

https://stackoverflow.com/a/63355706