# phpMyAdmin

## 安装 phpMyAdmin

安装 Apache, PHP

    apt-get install apache2 php7.0 php7.0-opcache php7.0-mysql

安装 php-mbstring, php-zip, php-bz2

    apt-get install php7.0-mbstring php7.0-zip php7.0-bz2

下载 phpMyAdmin-xxxxxx.zip，并解压

### 配置 phpMyAdmin

* 创建 config 目录
* 访问 `http://xxx/phpMyAdmin/setup/`

### 注意

* !! 安装 php 扩展后一定要重启 Apache2，仅仅 reload 是不够的 !!
