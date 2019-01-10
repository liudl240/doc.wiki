# zabbix_server 搭建
> 搭建zabbix_server 来实时监控服务器的情况
## postgres 数据库搭建
```
docker pull postgres
docker run --name postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```
## zabbix-web 搭建
```
docker run --name zabbix-web -e DB_SERVER_HOST="172.17.0.3" -e POSTGRES_DB="zabbix_db" -e POSTGRES_USER="username" -e POSTGRES_PASSWORD='passwd' -e ZBX_SERVER_HOST="zabbix-service-ip" -e PHP_TZ="Asia/Shanghai" -d  IMGES-ID
```
## zabbix-server 搭建
```
docker run --name zabbix-server -e DB_SERVER_HOST="172.17.0.3" -e POSTGRES_USER="username" -e POSTGRES_PASSWORD='passwd' -e POSTGRES_DB="zabbix_db" -p 10051:10051 -d  IMGES-ID
```