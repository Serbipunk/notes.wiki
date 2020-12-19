https://mingwang0824.pixnet.net/blog/post/26454608

```
1. 先用 "fdisk -l" 看硬碟編號
2. fdisk /dev/hdb
    n(新增一個Partition) -> P(Primary) -> w(寫入/離開)
3. mkdir /backup
4. mount /dev/hdb /backup
```