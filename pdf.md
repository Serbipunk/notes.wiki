# markdown to pdf 

```
brew install pandoc
pip install weasyprint
pandoc input.md -o output.pdf --pdf-engine=weasyprint
```


# compress

`ps2pdf`

https://askubuntu.com/a/243753

`ps2pdf -dPDFSETTINGS=/ebook input.pdf output.pdf`