# 已安装过apache2 再安装phpldapadmin安装不了
先安装 `sudo apt-get install slapd ldap-utils` 
一系列配置后，再安装 `sudo apt-get install phpldapadmin` 
结果：ldap可正常运行，phpldapadmin 虚拟目录进去不了

尝试以下操作：
1. 直接把phpldapadmin的目录(`usr/lib/share/phpldapadmin`) 软连接添加到站点目录下，可打开phpladpadmin首页，但是，登录时报了很多错，查看phpinfo();猜测可能是php的ldap模块未启动，于是有如下操作
2. 打开php.ini 开启扩展模块ldap.so，重启apache2，查看phpinfo();发现ldap模块还是未启用。于是重新再安装php7.0-ldap模块，安装后提示说已安装过了。查看一下php -m，发现ldap模块确实有了，也启动了，但是phpinfo中就没没。
3. 于是，把apache2卸载了，php7.0卸载了,phpldapadmin卸载了，libapache2-mod-php7.0卸载了，再重装所有的，发现还是不行。索性连php都无法正常运行，只有apache可正常运行。
4. 最后锁定是apache2的php模块未正常安装，于是再卸载libapahce2-mod-php7，发现说有东西(`/etc/php/7.0/apache2/*.d`)没删除，卸载不干净，删除后，再安装`libapache2-mod-php7`，这下看起来是正常的安装，最后php可正常用了，再安装phpldapadmin，终于正常了
