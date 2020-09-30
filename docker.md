## enter docker 

`sudo docker exec -it d4691d746e8c bash`


## restart docker

`sudo docker ps -a | grep collocation-service |awk '{print $1}' |xargs sudo docker restart`