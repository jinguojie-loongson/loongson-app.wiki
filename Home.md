Welcome to the loongson-app wiki!

![主页面](https://github.com/jinguojie-loongson/loongson-app/blob/master/doc/screenshot1.png)


![应用程序安装页面](https://github.com/jinguojie-loongson/loongson-app/blob/master/doc/screenshot2.png)

# 简 介

龙芯应用公社是一套完整的平台，包含前端和后端。

后端是Web服务器，前端是图形界面工具。

代码开发，供下游厂商定制。

# 开发环境

前端和后端都在龙芯平台上，操作系统是Loongnix（即Fedora21）。

* 后端使用PHP、Mysql，只使用了JQuery，没有使用其它任何框架。
* 前端使用的是Chrome APP实现图形界面。涉及到需要访问本地资源、必须root权限才能执行的功能，使用Python编写了一个小的脚本，开发自动启动，执行服务工作。

# 代码的使用

[[在Fedora21上搭建Web网站 | installation-on-f21-server]]

[[在Fedora21上安装客户端 | installation-on-f21-client]]


---

# FAQ

[[关于安装源代码的一些常见问题 | faq-installation]]