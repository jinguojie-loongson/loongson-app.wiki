# 在Fedora21上安装客户端

# 版本要求 #

龙芯Fedora21，2017.4.30以后都可以

http://www.loongnix.org/index.php/Loongnix

# 下载代码 #

切换到管理员

```
$ su
（输入密码）
```

# 安装客户端 #

```
# cd <loongson-app.git的完整路径>
# cd client
# ./app-client-1.0.0.sh
```

# 配置域名 #

在开发阶段，如果是在本机上安装的服务器， 那么还应该配置一个域名：

编译 [/etc/hosts] 文件，在最后面加入一行：

```
127.0.0.1               app.loongnix.org
```
# 测 试 #

在桌面上，有一个“应用公社”图标，点击运行
这时应该能够出现应用公社的主界面。