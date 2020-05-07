```bash
for i in `ls`; do   echo `pwd`/$i;   ls $i | wc -l; done
```