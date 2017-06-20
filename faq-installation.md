# 关于安装源代码的一些常见问题

我们本地想安装一套系统，有下列几个问题麻烦您提供给我们，谢谢！

1、安装文档（包含Apache与应用程序配置、数据库与应用程序配置，或者其他需要应用程序配置描述）

2、Mysql版本，或者mysql安装包（我们在https://dev.mysql.com/downloads/os-linux.html上找了一下，不知道该下载哪个版本）

3、数据库（表空间、表等完整的数据库，有部分应用数据更好）

* 答复：

1. 安装文档

https://github.com/jinguojie-loongson/loongson-app/wiki

我们搞开发都是在龙芯的loongnix（Fedora21龙芯版）上做的。

服务器如果使用中标服务器版本，应该也没有问题。

客户端：在中标64位桌面应该基本不用改源代码。

在中标32位桌面，仅需要做少量改动，这个我们在测试，目标是实现一套二进制在所有平台上都能够正常安装运行。马上会提交代码。

2. Mysql版本，都使用Fedora21内置的版本。

  如果是其它龙芯版本的操作系统，应该都有Mysql现成的软件包（可能需要连网安装，使用yum install命令）。

  目前没有对Mysql有什么特殊要求。

3. 数据库定义脚本在源代码中已经包含了，

  sql.txt   ， 位于https://github.com/jinguojie-loongson/loongson-app/tree/master/sql