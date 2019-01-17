## 添加代理转发端口
```
netsh interface portproxy add v4tov4 listenaddress=192.168.1.6 listenport=30001 connectaddress=192.168.80.130 connectport=30001
```

## 删除代理转发端口
```
netsh interface portproxy delete v4tov4 listenaddress=192.168.1.6 listenport=30001
```

## 查看代理转发端口
```
netsh interface portproxy show all
```