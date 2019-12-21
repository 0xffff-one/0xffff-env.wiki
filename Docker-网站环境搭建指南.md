# Docker 环境搭建指南

## 基本步骤
1. 首先在本地安装 [Docker](https://docs.docker.com/v17.09/engine/installation/linux/docker-ce/ubuntu/) 与 [Docker Compose](https://docs.docker.com/compose/)

2. 克隆本仓库
```
git clone https://github.com/0xffff-one/0xffff-env.git
```

3. 网站根目录为 `wwwroot`，需要让把它指向 [0xffff-flarum](https://github.com/0xffff-one/0xffff-flarum) 的本地目录，并安装依赖。

两种途径，可以直接克隆并重命名：
```
git clone https://github.com/0xffff-one/0xffff-flarum.git wwwroot
```

也可以用软链接的方式：
```
ln -s path/to/0xffff-flarum wwwroot
```

4. composer 安装依赖，然后 `docker-compose up -d` 启动环境，`https://localhost:8080` 进入 Flarum 安装界面。

> 
> 默认监听 `8443` 和 `8080` 端口，`8443` 为 `https` 端口，容器创建时会生成一个自签名的 https 证书。
> 

## 进阶
利用 [whistle](https://github.com/avwo/whistle) 代理工具，将 https://0xffff.one 映射到本地，方便进一步的调试
