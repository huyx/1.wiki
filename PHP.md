# PHP

链接

- [Awesome PHP](https://github.com/ziadoz/awesome-php)
- [Composer](https://getcomposer.org/)
- [Composer 中文网](http://www.phpcomposer.com/)
- [Packagist 中国全量镜像](http://pkg.phpcomposer.com/)

概念

- 依赖注入（Dependency Injection）

## Composer

### 全局安装 composer

    curl -sS https://getcomposer.org/installer | php
    mv composer.phar /usr/local/bin/composer

### 使用国内镜像的方法

修改 composer 的全局配置文件（推荐方式）

    composer config -g repo.packagist composer https://packagist.phpcomposer.com

修改当前项目的 composer.json 配置文件

    composer config repo.packagist composer https://packagist.phpcomposer.com

### 其他常用的 composer 命令

    composer update foo/bar
    composer update --lock  
