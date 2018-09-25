# 配置文件路径
* 配置ldap：`/etc/ldap/ldap.conf`
* 查看查询ldap命令:`ldapsearch -x`
* 重新配置ldap命令: `sudo dpkg-reconfigure slapd`
* 配置phpldapadmin: `/etc/phpldapadmin/config.php`

* 重启ldap: `systemctl restart slapd`
* 卸载ldap: `apt remove --purge slapd`