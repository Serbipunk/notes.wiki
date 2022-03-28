ref1: 
https://computingforgeeks.com/how-to-install-latest-rabbitmq-server-on-ubuntu-linux/

## install 

...

`sudo apt install rabbitmq-server`

## status

`systemctl status rabbitmq-server.service`

* profile
* Memory  

`sudo systemctl enable rabbitmq-server`

## RabbitMQ Management Dashboard

`sudo rabbitmq-plugins enable rabbitmq_management`

default user

`guest` and `guest`


## user

### add

example

```
sudo rabbitmqctl add_user jojorabbit 000123
sudo rabbitmqctl set_user_tags jojorabbit administrator
```

### delete

`rabbitmqctl delete_user user`

...

## Virtualhost 和权限有关的虚拟托管机

https://www.itread01.com/content/1527223213.html

...

`rabbitmqctl add_vhost /my_vhost`

