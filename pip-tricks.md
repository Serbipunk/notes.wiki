## install

https://pip.pypa.io/en/stable/installing/

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
./python get-pip.py
./python -m pip install numpy
```


-----

## module ctypes

`sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev`

https://stackoverflow.com/questions/41328451/ssl-module-in-python-is-not-available-when-installing-package-with-pip3

## module ssl


`apt-get install libffi-dev`

https://bugs.python.org/issue30090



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

## py 27 install opencv

`pip2 install opencv-python==4.2.0.32`

https://stackoverflow.com/a/63355706