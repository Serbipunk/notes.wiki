tuna: https://mirrors.tuna.tsinghua.edu.cn/help/pypi/

`sudo pip3 install -i https://pypi.tuna.tsinghua.edu.cn/simple --upgrade pip`

`pip install -i https://pypi.tuna.tsinghua.edu.cn/simple pip -U`


## windows

`$(userprofile)/pip/pip.ini`

```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = https://pypi.tuna.tsinghua.edu.cn
```

https://www.cnblogs.com/xiaofeng91/p/14840128.html

`pip install package_name -i http://pypi.douban.com/simple --trusted-host pypi.douban.com`


## linux
https://www.jianshu.com/p/ac4df573b9d9

conf file 
```
/etc/pip.conf
~/.pip/pip.conf
~/.config/pip/pip.conf
```

```
[global]
index-url = http://pypi.douban.com/simple #豆瓣源，可以换成其他的源
extra-index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = 
    pypi.douban.com            #添加豆瓣源为可信主机，要不然可能报错
    pypi.tuna.tsinghua         #清华
timeout = 120
```

## install pip


https://pip.pypa.io/en/stable/installing/

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

python get-pip.py
```

## set config file

Per-user:

On Unix the default configuration file is: `$HOME/.config/pip/pip.conf`

 which respects the `XDG_CONFIG_HOME` environment variable.


https://pip.pypa.io/en/stable/user_guide/

example:

```
[global]
index-url = http://pypi.douban.com/simple #豆瓣源，可以换成其他的源
extra-index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = 
    pypi.douban.com            #添加豆瓣源为可信主机，要不然可能报错
    pypi.tuna.tsinghua         #清华
timeout = 120
```

https://www.jianshu.com/p/ac4df573b9d9


## dev feature list

https://pip.pypa.io/en/stable/news/

## uninstall

https://www.activestate.com/resources/quick-reads/how-to-uninstall-python-packages/

## pip install package without update all-dependencies

`--no-deps`

https://discuss.pytorch.org/t/how-to-upgrade-torchvision-without-upgrading-torch/63090

-------------

pip国内的一些镜像

*阿里云 http://mirrors.aliyun.com/pypi/simple/ 
*中国科技大学 https://pypi.mirrors.ustc.edu.cn/simple/ 
*清华大学 https://pypi.tuna.tsinghua.edu.cn/simple/ 
*中国科学技术大学 http://pypi.mirrors.ustc.edu.cn/simple/


https://blog.csdn.net/lzhdlw/article/details/84176613