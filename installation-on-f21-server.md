# 在Fedora21上搭建Web网站 #

## 版本要求 ## 

龙芯Fedora21，2017.4.30以后都可以

http://www.loongnix.org/index.php/Loongnix

## 下载代码 ##

https://github.com/jinguojie-loongson/loongson-app

使用“clone or download”按钮，下载代码，解压缩

假设得到目录名称是loongson-app。

## HTTP服务 ##

以管理员身份执行：

```
# cp -rf loongson-app /var/www/html/app
# service httpd start
```


## 数据库 ##

以管理员身份执行：

```
# yum install -y mysql-server
```

编译[/etc/my.cnf]文件，增加两处：

注意：[mysqld]在原来文件中已经有这个标签，只需要添加下面的两行。[client]标签原来没有，需要连同标签一起添加。

```
[mysqld]
character_set_server=utf8
init_connect='SET NAMES utf8'
[client]
default_character_set=utf8
```

重启数据库服务：

```
# service mysqld restart
```

导入数据：

```
# mysql -u root
MariaDB [(none)]> source <loongson-app的完整路径>/sql/sql.txt ;
```

配置业务文件目录：

```
1、在服务器上创建业务文件目录，推荐使用“/opt/data”
  cp -rf /var/www/html/app/data /opt/data
2、加上必要的权限设置
  chmod 777 /opt/data -R
3、修改配置文件
  vi /var/www/html/app/php/_config.inc
  将其中的 $app_data_url 的值改为 /opt/data
```
配置SMTP电子邮件
```
1、打开配置文件_config.inc
  vi /var/www/html/app/php/_config.inc
2、配置参数值
  $smtpserver = "";//SMTP服务器 例：mail.loongson.cn、smtp.qq.com （根据邮箱的类型配置SMTP服务器）
  $smtpserverport = 25;//SMTP服务器端口
  $smtpusermail = "";//SMTP服务器的用户邮箱  （邮箱的用户账号）
  $smtpuser = "";//SMTP服务器的用户帐号 （邮箱的用户账号）
  $smtppass = "";//SMTP服务器的用户密码 （邮箱的密码）
```
# 测 试 # 

启动浏览器，访问 http://localhost/app

应该能够看到网站界面。

# 常见问题 # 

* X86 CentOS上，发送邮件不成功（错误信息Error number:13，Error message:Permission denied）

排除网络问题之外，需要关闭防火墙：

```
# /etc/init.d/iptables stop
```

另外还有停掉selinux：

```
# setsebool -P httpd_can_network_connect 1
```

参考：
http://blog.csdn.net/pennyliang/article/details/7342042

* 上传文件大小限制

[/etc/php.ini]

```
upload_max_filesize = 500M
post_max_size = 800M
```

* X86 CentOS上，注册用户时出现“date(): It is not safe to rely on the system's timezone settings”

解决：（参考 http://www.2cto.com/os/201210/158970.html）

[/etc/php.ini]

```
date.timezone = "Asia/Shanghai"
```