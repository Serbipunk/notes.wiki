## list last modified

`find ./*.zip -mtime -1`

## loop

```bash
for i in `ls`; do   echo `pwd`/$i;   ls $i | wc -l; done
```

## xargs

`find train_segmentations/ -name *.png | xargs -i basename {} .png >> /tmp/id.txt`