## 安装

* 操作系统：Ubuntu 14.04
* PHP 版本：7.0.8

用 pecl 安装:

    pecl install seaslog

创建 /etc/php/7.0/mods-available/seaslog.ini:

    extension=seaslog.so

启用 php 扩展：

    phpenmod seaslog

## 使用

参考： http://neeke.github.io/SeasLog/