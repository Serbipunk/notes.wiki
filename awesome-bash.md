## list last modified

`find ./*.zip -mtime -1`

## loop

```bash
for i in `ls`; do   echo `pwd`/$i;   ls $i | wc -l; done
```

## xargs

`find train_segmentations/ -name *.png | xargs -i basename {} .png >> /tmp/id.txt`

## example

![image](https://github.com/user-attachments/assets/53ddd829-82fa-4e5c-bf7b-28bc1627c980)


## register an exit hook

```bash
WORK_DIR=$(mktemp -d)
cleanup() {
    rm -rf "${WORK_DIR}"
}
trap cleanup EXIT
```
