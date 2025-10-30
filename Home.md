Welcome to the xprofiler wiki!

## 构建镜像

### Linux

#### x64

~~https://hub.docker.com/r/fengmk2/xprofiler-centos8/tags~~

https://hub.docker.com/r/fengmk2/xprofiler-centos8-nodejs24/tags

#### arm64

~~https://hub.docker.com/r/fengmk2/xprofiler-centos8-arm64/tags~~

https://hub.docker.com/r/fengmk2/xprofiler-centos8-arm64-nodejs24/tags

#### Node.js >=24

需要 g++11

```bash
yum install -y gcc-toolset-11 gcc-toolset-11-gcc-c++ make
scl enable gcc-toolset-11 bash
g++ --version
```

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
cd /etc/yum.repos.d/
mkdir backup && mv *repo backup/
curl https://mirrors.aliyun.com/repo/Centos-vault-8.5.2111.repo -o /etc/yum.repos.d/CentOS-Base.repo
yum clean all && yum makecache
yum repolist all

# install tools
yum install python38 gcc-c++ make python38-pip git -y

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash

yum install -y gcc-toolset-11 gcc-toolset-11-gcc-c++ make
scl enable gcc-toolset-11 bash
g++ --version

```

glibc 版本

```bash
ldd --version
ldd (GNU libc) 2.28
Copyright (C) 2018 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
Written by Roland McGrath and Ulrich Drepper.


strings /lib64/libc.so.6 | grep GLIBC_

GLIBC_2.17
GLIBC_2.18
GLIBC_2.22
GLIBC_2.23
GLIBC_2.24
GLIBC_2.25
GLIBC_2.26
GLIBC_2.27
GLIBC_2.28
```

### Windows

#### 阿里云无影镜像

Windows 2022，镜像分享码：98909708 ~~31704693~~

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/8dd421b9-a3e7-4823-b352-a31ad326c74f" />

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/7fe05be7-060e-47cb-86de-276db2778606" />


## 参考

- Node.js 官方工具链 https://github.com/nodejs/node/blob/main/BUILDING.md#official-binary-platforms-and-toolchains




