# 安装

## 下载代码
将ko的代码从github上下载后，部署在服务器任意目录即可，下载地址：https://github.com/zhangchu/ko

## 配置WEB服务器
以nginx + php-fpm为例

`server {
    listen       80;
    server_name  localhost;
    location / {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_param  SCRIPT_FILENAME  /usr/share/php/ko/entry.php;
        include        fastcgi_params;
    }
}
`

# 目录结构