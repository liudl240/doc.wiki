# 搭建zabbix_agent 服务
> 监控服务的运行情况
## 在docker 中部署zabbix_agent
```
docker pull zabbix/zabbix-agent
docker run --net=host --name zabbix-agent-1 -v /mnt/mydata/zabbix/zabbix_agent/zabbix_agentd.conf:/etc/zabbix/zabbix_agentd.conf -d IMGAE_ID
```
## 修改配置文件
```
Server= zabbix-service-IP
ServerActive=zabbix-service-IP:zabbix-service-PORT
Hostname=zabbix-agent-hostname
```
## 测试
```
#docker exec -it  dd49c46baa62 /bin/bash
bash-4.3# zabbix_get -s 39.108.155.166  -k agent.ping
1
```