```
sudo apt-get install samba samba-common
sudo smbpasswd -a root
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo vi /etc/samba/smb.conf
sudo /etc/init.d/samba restart
```


```
[data]
   comment = share folder
   browseable = yes
   path = /data
   create mask = 0777
   directory mask = 0777
   valid users = root
   force group = nogroup
   public = yes
   available = yes
   writable = yes
```