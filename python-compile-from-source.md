https://www.build-python-from-source.com/

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev liblzma-dev tk-dev

cd /tmp/
wget https://www.python.org/ftp/python/3.11.2/Python-3.11.2.tgz
tar xzf Python-3.11.2.tgz
cd Python-3.11.2

sudo ./configure --prefix=/opt/python/3.11.2/ --enable-optimizations --with-lto --with-computed-gotos --with-system-ffi --enable-shared
sudo make -j "$(nproc)"
sudo ./python3.11 -m test -j "$(nproc)"
sudo make altinstall
sudo rm /tmp/Python-3.11.2.tgz

sudo /opt/python/3.11.2/bin/python3.11 -m pip install --upgrade pip setuptools wheel
```
