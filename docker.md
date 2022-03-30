## enter docker 

`sudo docker exec -it d4691d746e8c bash`


## restart docker

`sudo docker ps -a | grep collocation-service |awk '{print $1}' |xargs sudo docker restart`



## 面试题

http://m.bjpowernode.com/hot/608.html

https://www.nowcoder.com/discuss/460344?channel=-2&source_id=discuss_terminal_discuss_sim


Docker容器包括应用程序及其所有依赖项，但与其他容器共享内核。
作为主机操作系统上用户空间中的独立进程运行。

