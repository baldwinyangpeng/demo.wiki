# 安装Gitlab

## 在CentOS系统上，下面的命令将会打开系统防火墙HTTP和SSH访问。

  * sudo yum install curl policycoreutils openssh-server openssh-clients
  * sudo systemctl enable sshd
  * sudo systemctl start sshd
  * sudo yum install postfix
  * sudo systemctl enable postfix
  * sudo systemctl start postfix
  * sudo firewall-cmd --permanent --add-service=http
  * sudo systemctl reload firewalld 


## 添加GitLab镜像源并安装
* curl -sS http://packages.gitlab.com.cn/install/gitlab-ce/script.rpm.sh | sudo bash


## 这是官方的yum源，安装速度会比较慢，可以使用国内源，修改如下文件即可：
  * vim /etc/yum.repos.d/gitlab_gitlab-ce.repo

### 修改内容如下：
    [gitlab-ce]
    name=gitlab-ce
    baseurl=http://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/yum/el7
    repo_gpgcheck=0
    gpgcheck=0
    enabled=1
    gpgkey=https://packages.gitlab.com/gpg.key

## 然后执行安装命令：
    * sudo yum install gitlab-ce

## 配置并启动 GitLab
* sudo gitlab-ctl reconfigure

## 假如GitLab在访问的时候经常502，原因可能是内存不足，可以配置虚拟内存
* sudo dd if=/dev/zero of=/swapfile bs=1024 count=2048k
* sudo mkswap /swapfile
* sudo swapon /swapfile
* sudo vim /etc/fstab
