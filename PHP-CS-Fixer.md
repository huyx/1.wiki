按照编码标准格式化 PHP 代码。

* [FriendsOfPHP/PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)
* [Automatically format code to match PSR standards with PhpStorm](http://tzfrs.de/2015/01/automatically-format-code-to-match-psr-standards-with-phpstorm/)
  - 注意：其中的 Parameters 过时，参见下面的说明

## 安装

Windows 平台。

可以在主页下载，放到 d:\bin，并在 d:\bin 下创建一个 php-cs-fixer.cmd:

    @php "%~dp0php-cs-fixer.phar" %*

## 在 PHPStorm 中配置工具

* File/Settings/Tools/External Tools

添加一个工具并设置：

* Name: php-cs-fixer
* Show in: Main menu, Editor menu, Project views.
* Program: d:\php\php-cs-fixer.cmd
* Parameters: --level=psr2 --verbose --config=sf23 fix "$FilePath$"
* Working directory: $ProjectFileDir$

好了！