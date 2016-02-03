# rewrite
统一入口先加载应用配置，然后根据用户请求的域名和uri先进行rewrite规则的匹配，然后在进行路由规则的处理，默认情况下应用可以没有rewrite规则

# 配置
每个应用拥有自己的一个rewrite配置文件，可以在site.ini里面进行设置，如：

    [app_default]
    documentroot = /usr/share/php/ko/apps/def/htdocs
    templateroot = /usr/share/php/ko/apps/def/templates
    rewriteconf = /usr/share/php/ko/apps/def/conf/rewrite.txt

文件中可以编写相应的rewrite规则，如：

    /hello2 hello
    /hello3 hello 301

    /hello4/(.*) /hello?p4=$1
