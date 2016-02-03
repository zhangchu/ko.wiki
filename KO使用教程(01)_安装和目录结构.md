# 安装
## 下载KO代码
将ko的代码从github上下载后，部署在服务器任意目录即可，下载地址：[https://github.com/zhangchu/ko](https://github.com/zhangchu/ko)

下面以 /usr/share/php/ko 为例

## 下载smarty
ko并没有单独实现模板引擎，缺省是依赖smarty，下载地址：[http://www.smarty.net/download](http://www.smarty.net/download)

下面以 /usr/share/php/Smarty-3.1.21 为例

## 配置WEB服务器
以nginx + php-fpm为例，将所有脚本请求，全部路由到统一入口entry.php

    server {
        listen       80;
        server_name  localhost;

        location / {
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_param  SCRIPT_FILENAME  /usr/share/php/ko/entry.php;
            include        fastcgi_params;
        }
    }

# 目录结构

    |- entry.php            代码统一入口文件
    |- conf/                配置文件目录
    |-      site.ini        默认的站点配置
    |- apps/                ko推荐使用模块化的开发方式，这是模块的默认位置，
                            也可以通过配置设置为其他目录
    |- ...                  其他文件和目录都是ko的库函数，暂时可以不用关心