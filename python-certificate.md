`/Applications/Python\ 3.9/Install\ Certificates.command`

```bash
python -m pip install --upgrade certifi

export SSL_CERT_FILE=$(python -m certifi)
```