## 安装 Ubuntu 并设置文件夹共享

安装 VMWare Player。

安装 Ubuntu，安装时设置：

* 网络采用：桥接模式
* 可以删掉用的硬件

安装完成后：

	sudo apt-get update
	sudo apt-get upgrade

安装 VMWare Tools

	sudo mount /dev/cdrom /media/cdrom
	cd /tmp
	tar xzvf /media/cdrom/VMWareTools...tar.gz
	cd vmware-tools-distrib
	sudo ./vmware-install.pl

基本上一路回车就行了。

说明：安装过程中，提示说推荐使用 open-vm-tools，我尝试了一下，发现共享文件夹功能不能实现，不知道什么道理。

安装完成后, 设置文件夹共享，共享文件夹会挂载在 `/mnt/hgfs` 目录下。
