# Docker安装

## Ubuntu 14.04 16.04 (使用apt-get进行安装)

```bash
# step 1: 安装必要的一些系统工具
sudo apt-get update
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
# step 2: 安装GPG证书
curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
# Step 3: 写入软件源信息
sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
# Step 4: 更新并安装 Docker-CE
sudo apt-get -y update
sudo apt-get -y install docker-ce

# 安装指定版本的Docker-CE:
# Step 1: 查找Docker-CE的版本:
# apt-cache madison docker-ce
#   docker-ce | 17.03.1~ce-0~ubuntu-xenial | http://mirrors.aliyun.com/docker-ce/linux/ubuntu xenial/stable amd64 Packages
#   docker-ce | 17.03.0~ce-0~ubuntu-xenial | http://mirrors.aliyun.com/docker-ce/linux/ubuntu xenial/stable amd64 Packages
# Step 2: 安装指定版本的Docker-CE: (VERSION 例如上面的 17.03.1~ce-0~ubuntu-xenial)
# sudo apt-get -y install docker-ce=[VERSION]
```

# 使用阿里Docker镜像加速

## 注册并开通镜像服务

    https://cr.console.aliyun.com

然后在“镜像加速器”可以看到镜像加速地址。

Docker客户端版本大于1.10.0，可以通过修改daemon配置文件/etc/docker/daemon.json来使用加速器：

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["[加速地址]"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

> ubuntu 14.04 重启docker服务即可：

    service docker restart


# 参考：

* [Docker安装](https://yq.aliyun.com/articles/110806)
* [Docker技术-云栖社区]https://yq.aliyun.com/topic/78)