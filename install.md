## 安装包下载

我们已经为常见linux发行版制作了ossfs安装包，请从这里下载。
[这里](https://github.com/aliyun/ossfs/releases)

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