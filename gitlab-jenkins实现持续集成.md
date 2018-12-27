# gitlab+jenkins实现持续集成
---
## 前言
>>>**_为什么需要部署持续化集成_**<br>

>>原因如下：<br>

>~没有持续化集成：~<br>
在没有持续化集成的时候，我们整个流程是：<br>
开发人员开发完成项目，提交到项目软件包到运维，上线部署，运维部署，
>_有持续化集成：_<br>

## 搭建gitlab

* 安装gitlab：<br>
```
wget https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/7/gitlab-ce-11.4.3-ce.0.el7.x86_64.rpm
yum -y install gitlab-ce-11.4.3-ce.0.el7.x86_64.rpm
```
* 修改配置文件：
```
vim /etc/gitlab/gitlab.rb
external_url 'http://www.XXXX.com'
```
>注意事项：
上面的访问端口不可以和现在的已存在的端口冲突，此外需要配置的ssl，需要在下文中添加ssl
* 服务管理相关
启动gitlab服务：
```
gitlab-ctl reconfigure
gitlab-ctl start
```
* 修改密码
页面访问[站点http://www.xxxx.com](http://www.xxxx.com "你上面修改的url:http://www.xxxx.com")并初始化root管理员密码：

* 修改成功后登陆

**_备份以后的gitlab中的文件_**
* 备份脚本
```
cat  /SHELL/gitlab_bak.sh 
#!/bin/bash
#Thu Dec 27 15:04:52 CST 2018
#james.liu
#####
##只保存最新的三分备份文件
##备份gitlab文件
###	
	delbak(){
	find /var/opt/gitlab/backups/ -ctime +3  -type f -exec rm -rf {} \;
	}
	backup(){
	gitlab-rake gitlab:backup:create
}
delbak
backup
```
* 周期任务
```
0 6 * * *  /SHELL/gitlab_bak.sh
```

## 搭建jenkins
