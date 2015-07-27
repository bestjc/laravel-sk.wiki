Welcome to the laravel-sk wiki!

本文基于Ubuntu 安装LNMP 、Composer、Laravel，默认你已经安装了 Ubuntu14.04 linux 环境，其它*Unix系操作类似。

将会涉及以下工具：

- Ubuntu 14.04 LTS
- Php 5.6 +
- Composer
- Laravel 5.1
- Nginx (如果你只是用作本地测试，Nginx 可作为选装工具，php5.6 已内置了一个服务器)

## 安装 php 5.6

```
$ sudo apt-get update
$ sudo apt-get install curl (ubuntu 可能已经内置了这个工具)
$ sudo add-apt-repository ppa:ondrej/php5-5.6
$ sudo apt-get update
$ sudo apt-get install php5
$ php5 -v
```

## 安装 Composer

```
$ curl -sS https://getcomposer.org/installer | php
$ sudo mv composer.phar /usr/local/bin/composer # 将composer.phar 移动到bin目录下，方便全局使用

```

## 安装 laravel 5.1 (通过 Composer Create-Project)

```
$ composer create-project laravel/laravel --prefer-dist

```

比较粗糙，后续会有更新、、、、、、、
