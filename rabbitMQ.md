installing & start service & start web monitor

https://www.vultr.com/docs/how-to-install-rabbitmq-on-ubuntu-16-04-47

## 允许写入权限

在用户界面操作


## exchange name & routing key 

https://www.cnblogs.com/love-cj/p/8250190.html


## ack and nack

[link](https://www.rabbitmq.com/confirms.html)

basic.ack is used for positive acknowledgements

basic.nack is used for negative acknowledgements (note: this is a RabbitMQ extension to AMQP 0-9-1)


## 

```
sudo rabbitmqctl list_connections pid name state user connected_at host peer_port channels send_pend recv_cnt >> user_details.csv

sort -k 12 -n user_details.csv >> user_details_sorted.csv
```

从前往后选   user_details_sorted.csv  里最后一列是个位数的链接