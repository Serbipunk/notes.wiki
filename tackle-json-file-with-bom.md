```python
    out = io.open(semantic_fname,'w',encoding='utf-8')
    out.write(dumps)
    out.flush()
    out.close()
```