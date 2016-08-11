# PHP

笔记

* [[Composer]] | [[PECL]] | [[phpMyAdmin]] | [[Xdebug]] | [[PHPUnit]] | [[PHP_CodeSniffer]] | [[PHP-CS-Fixer]]
* [[PhpRedis]] | [[Seaslog]]

常用链接

- [Awesome PHP](https://github.com/ziadoz/awesome-php)
- [Composer 官网](https://getcomposer.org/)
- [Composer 中文网](http://www.phpcomposer.com/)
- [Packagist 中国全量镜像](http://pkg.phpcomposer.com/)
- [PSR](http://www.php-fig.org/psr/) | [中文版](https://github.com/PizzaLiu/PHP-FIG)

技术、文档

- [PHP The Right Way](http://www.phptherightway.com/) | [PHP 之道](http://laravel-china.github.io/php-the-right-way/)
- [PHP Best Practices](https://phpbestpractices.org)
- [DesignPatternsPHP](https://github.com/domnikl/DesignPatternsPHP)
- [How to change configuration settings](http://php.net/manual/en/configuration.changes.php) | [怎样修改配置设定](http://php.net/manual/zh/configuration.changes.php)

概念

- 依赖注入（Dependency Injection）

软件包

- [monolog](https://github.com/Seldaek/monolog)
- [php-console](https://github.com/barbushin/php-console)
- symfony/debug -- 调试工具，使用简单
- [tracy/tracy] -- 调试工具，使用简单，功能更强大
- [hashids/hashids](https://github.com/ivanakimov/hashids.php) -- 把整数数组编码、解码，支持很多语言：PHP, Javascript, Python, ...

工具

- [phpDocumentor](https://www.phpdoc.org/)
- [apigen](http://apigen.org/) -- 比较好用

## 技巧

### 保存密码，校验密码

用到的函数：

* password_hash
* password_verify

特点：

* 要求 PHP 5.5.0 及以上版本
* 自动加盐，对于同一个密码，每次 hash 结果不同

参考:

* http://www.php.net/manual/en/book.password.php
* https://phpbestpractices.org/#passwords
