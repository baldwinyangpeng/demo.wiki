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

# jenkins Freestyle job 和 Pineline job

## FreeStyle Job:

　　1. 需要在页面添加模块配置项与参数完成配置

　　2. 每个Job仅能实现一个开发功能

　　3. 无法将配置代码化，不利于Job配置迁移与版本控制

　　4. 逻辑相对简单，无额外学习成本

 

## Pipeline Job：
　　1. 所有模块，参数配置都可以体现为一个Pipeline脚本

　　2. 可以定义多个Stage构建为一个Pipeline工作集

　　3. 所有配置代码化，方便Job配置迁移与版本控制

　　4. 需要Pipeline脚本语法基础，学习成本高

 

## Pipeline 基本架构

　　1. 所有代码块包裹在Pipeline{} 层内

　　2. stages{} 层用来包含Pipeline中的所有stage子层

　　3. stage{} 层用来包含具体需要编写任务的steps{} 子层

　　4. steps{} 层用来添加我们具体需要调用的模块语句


安装git

yum install git curl -y

git config --system http.sslVerify false





