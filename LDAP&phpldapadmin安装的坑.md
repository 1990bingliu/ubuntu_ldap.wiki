# phpldapadmin安装后登录不上
问题：安装好LDAP后，使用`ldapsearch -x` 查得的结果有不对,好像少了什么信息，同时在phpldapadmin中也一直登录不上

解决：在安装LDAP过程中，要求输入DNS域名，如:exampl.com,www.test.com等这里，需要注意配置ldap.conf文件时base这一项需要与输入的DNS名完全对得上，exampl.com的应为`dc=exampl,dc=com` 而 www.test.com 的应为 `dc=www,dc=test,dc=com` 如此类推。
