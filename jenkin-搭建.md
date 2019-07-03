# 搭建jenkins
## Jenkins安装配置管理
* 添加yum仓库源

    wget https://pkg.jenkins.io/redhat-stable/jenkins.repo

    rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key

* 保证系统Java版本为8.0或8.0以上

    yum -y install java
    
    java -version

* 关闭系统防火墙

    systemctl stop firewalld
    systemctl disable firewalld

## Jenkins安装与初始化配置

* Yum源安装Jenkins最新版本

    yum -y install jenkins


* 创建Jenkins系统用户

    useradd deploy


* 更改Jenkins启动用户与端口

    vi /etc/sysconfig/jenkins
    ...
    JENKINS_USER=deploy
    JENKINS_PORT=8080
    ...

    chown -R deploy:deploy /var/lib/jenkins
    chown -R deploy:deploy /var/log/jenkins
    chown -R deploy:deploy /var/cache/jenkins


* 启动Jenkins

    systemctl start jenkins

