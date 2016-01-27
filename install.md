## 安装包下载

我们已经为常见linux发行版制作了ossfs安装包，请从下面链接下载。

### ossfs 1.7.9.3

[Ubuntu14.04 64bits](http://gosspublic.alicdn.com/ossfs/ossfs_1.7.9.3_ubuntu14.04_amd64.deb)

[CentOS7.0 64bits](http://gosspublic.alicdn.com/ossfs/ossfs_1.7.9.3_centos7.0_x86_64.rpm)

[CentOS6.5 64bits](http://gosspublic.alicdn.com/ossfs/ossfs_1.7.9.3_centos6.5_x86_64.rpm)

### ossfs 1.7.9.2

[CentOS5.7 64bits](http://gosspublic.alicdn.com/ossfs/ossfs_1.7.9.2_centos5.7_x86_64.rpm)

## 安装运行

**Ubuntu**

首先安装gdebi，然后使用gdebi安装。

```
sudo apt-get update
sudo apt-get install gdebi-core
sudo gdebi your_ossfs_package
```

**CentOS 6.5及以上**

```
sudo yum localinstall your_ossfs_package
```

**CentOS 5.7**

```
sudo yum localinstall your_ossfs_package --nogpgcheck
```