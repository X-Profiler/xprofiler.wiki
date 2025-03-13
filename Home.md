Welcome to the xprofiler wiki!

## 构建镜像

### Linux

#### x64

https://hub.docker.com/r/fengmk2/xprofiler-centos8/tags

#### arm64

https://hub.docker.com/r/fengmk2/xprofiler-centos8-arm64/tags


##### 下面是镜像构建记录以备忘

```bash
docker pull --platform=linux/arm64 centos:centos8
docker run --platform=linux/arm64 -it centos:centos8 bash

[root@06126bc6526e /]# uname -a
Linux 06126bc6526e 6.12.15-orbstack-00304-gd0ddcf70447d #60 SMP Tue Feb 18 19:55:47 UTC 2025 aarch64 aarch64 aarch64 GNU/Linux
```

```bash
docker run --platform=linux/arm64 -dit --name my_centos8_arm64 centos:centos8

docker exec -it my_centos8_arm64 bash

# change yum source https://www.cnblogs.com/BlueSky2021/articles/17790478.html
# install tools
yum install python38 gcc-c++ make python38-pip git -y

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash
```

## 参考

- Node.js 官方工具链 https://github.com/nodejs/node/blob/main/BUILDING.md#official-binary-platforms-and-toolchains




