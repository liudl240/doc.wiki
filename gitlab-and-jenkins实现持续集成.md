# gitlab+jenkins实现持续集成
---
## 前言
>>**_为什么需要部署持续化集成_**<br>

>~没有持续化集成：~


>开发人员开发完成项目，提交到项目软件到运维，上线部署，运维部署,部署成功，测试人员测试

>_有持续化集成：_

>开发人员开发完成项目，提交到项目软件到到gitlab，上传到gitlab之后通过webhook触发jenkins实现自动部署。测试人员测试。

---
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

**_定期备份gitlab中的文件_**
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
* 其他的
> 禁止注册
>
---
## 搭建jenkins
***
### 安装java
* 安装JDK
```
cd /DOWNLOAD/
wget http://download.oracle.com/otn-pub/java/jdk/8u191-b12/2787e4a523244c269598db4e85c51e0c/jdk-8u191-linux-x64.tar.gz
tar -xf jdk-8u191-linux-x64.tar.gz
```
* 修改配置文件：
```
vim /etc/profile #使用vim打开文件，并在最后添加入下面的配置信息
#java environment
export JAVA_HOME=/usr/local/src/jdk1.8.0_131
export CLASSPATH=.:${JAVA_HOME}/jre/lib/rt.jar:${JAVA_HOME}/lib/dt.jar:${JAVA_HOME}/lib/tools.jar
export PATH=$PATH:${JAVA_HOME}/bin
```
* 加载配置新配置文件：
```
source /etc/profile
```
* 检查是否安装成功：
```
#java -version
java version "1.8.0_131"
Java(TM) SE Runtime Environment (build 1.8.0_131-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.131-b11, mixed mode)
```
>出现上面文本即说明安装成功
***
### 安装jenkins
***
* 安装jenkins
```
cd /DOWNLOAD/
wget https://pkg.jenkins.io/redhat/jenkins-2.149-1.1.noarch.rpm
yum -y install jenkins-2.149-1.1.noarch.rpm
```
* 修改配置文件：
/etc/sysconfig/jenkins
JENKINS_USER="root"
JENKINS_PORT="8099"
* 别名java到/usr/bin/java：
ln -s /usr/local/src2/jdk1.8.0_131/bin/java /usr/bin/java
>>没有别名到该位置，或者java没有在该位置启动时候会出现如下报错：
```
systemctl status jenkins
● jenkins.service - LSB: Jenkins Automation Server
Loaded: loaded (/etc/rc.d/init.d/jenkins; bad; vendor preset: disabled)
Active: failed (Result: exit-code) since Thu 2018-11-01 04:34:13 EDT; 1min 9s ago
Docs: man:systemd-sysv-generator(8)
Process: 13352 ExecStart=/etc/rc.d/init.d/jenkins start (code=exited, status=1/FAILURE)
				
Nov 01 04:34:13 localhost.localdomain systemd[1]: Starting LSB: Jenkins Automation Server...
Nov 01 04:34:13 localhost.localdomain runuser[13357]: pam_unix(runuser:session): session opened for user root by (uid=0)
Nov 01 04:34:13 localhost.localdomain jenkins[13352]: Starting Jenkins bash: /usr/bin/java: No such file or directory
Nov 01 04:34:13 localhost.localdomain runuser[13357]: pam_unix(runuser:session): session closed for user root
Nov 01 04:34:13 localhost.localdomain jenkins[13352]: [FAILED]
Nov 01 04:34:13 localhost.localdomain systemd[1]: jenkins.service: control process exited, code=exited status=1
Nov 01 04:34:13 localhost.localdomain systemd[1]: Failed to start LSB: Jenkins Automation Server.
Nov 01 04:34:13 localhost.localdomain systemd[1]: Unit jenkins.service entered failed state.
Nov 01 04:34:13 localhost.localdomain systemd[1]: jenkins.service failed
```
* 启动服务，并实现开机自启
```
systemctl enable jenkins
systemctl start jenkins
```
* 登录jenkins，修改密码
>进入选择jenkins插件，选择none，然后install
* 安装插件
>点击系统管理，点击插件管理，点击Available，选择下面的插件安装后并且重启jenkins即可<br>
>插件列表：Gitlab Hook、Build Authorization Token Root、Publish Over SSH、Gitlab Authentication、Gitlab、Git Parameter
* 其他
>禁止注册<br>
>禁止非登录的用户查看<br>
---
## 配置jenkins+gitlab
* 在gitlab中创建一个项目
> 点击New project,输入Project name：james_test,再点击Create Project，完成配置。
* 配置jenkins
* **配置ssh**
> 点击系统管理，选择系统设置，找到Publish over SSH，配置SSH Server，测试成功即可
* **配置**
> 点击New 任务，输入item名字，点击构建自由风格的软件项目，点击ok

>点击完ok，跳转到配置页面，输入描述，选择git代码管理，配置好git，选择Build when a change is pushed to GitLab. GitLab webhook URL: http://www.XXX.com:8099/project/james_test,点击Generate生成Secret token，点击。

* 通过jenkins生成的Secret token以及GitLab webhook URL配置gitlab
> 在gitlab的james_test项目中点击Settings,点击Integrations,输入URL以及Secret Token，选择需要触发的事件，点击add webhook,即可。
* 测试

