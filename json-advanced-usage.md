```python
with codecs.open(opj(tar_dir, "sql_info.json"), "w", encoding="utf-8") as f:
    f.write(json.dumps(details, indent=4, ensure_ascii=False))
```