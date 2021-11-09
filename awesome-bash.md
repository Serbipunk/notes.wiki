```bash
for i in `ls`; do   echo `pwd`/$i;   ls $i | wc -l; done
```


`find train_segmentations/ -name *.png | xargs -i basename {} .png >> /tmp/id.txt`