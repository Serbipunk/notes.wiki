

## install

ubuntu

https://stackoverflow.com/a/69074383

```
sudo apt install libcurl4-openssl-dev libssl-dev
pip install pycurl
```

windows

https://stackoverflow.com/a/47134766

https://www.lfd.uci.edu/~gohlke/pythonlibs/#pycurl

## ts

### [curl: (60) SSL certificate problem]

Use cURL with `-k` option which allows curl to make insecure connections, that is cURL does not verify the certificate.

https://stackoverflow.com/a/24618403

## examples

### file upload

```python

```

### basic file download

```python
def download(arg):
    url, path = arg
    if os.path.isfile(path):  # if download success
        return
    http_code = 0
    try:
        with open(path, "wb") as f:
            curl = pycurl.Curl()
            curl.setopt(pycurl.URL, url)
            curl.setopt(pycurl.WRITEDATA, f)
            curl.setopt(pycurl.CONNECTTIMEOUT, 5)
            curl.setopt(pycurl.TIMEOUT, 8)
            curl.setopt(pycurl.VERBOSE, False)
            curl.perform()
            http_code = curl.getinfo_raw(pycurl.HTTP_CODE)
            curl.close()
    except Exception as e:
        logger.error(e)
        logger.error(traceback.format_exc())
        return
    if http_code // 100 != 2:
        logger.error(f"http_code: {http_code}")
        return
    return
```


https://web.archive.org/web/20181230101555/https://www.angryobjects.com/2011/10/15/http-with-python-pycurl-by-example/

http://pycurl.io/docs/latest/quickstart.html
