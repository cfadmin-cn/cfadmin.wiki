<p>
  <a href="https://github.com/CandyMi/core_framework/blob/master/LICENSE">
  <img src="https://img.shields.io/badge/license-BSD-brightgreen.svg"></a>
  <a href="https://www.lua.org/">
  <img src="https://img.shields.io/badge/Language-Lua-blue.svg"></a>
  <a href="https://github.com/CandyMi">
  <img src="https://img.shields.io/badge/Author-CandyMi-red.svg"></a>
</p>

<p>
  <img src="https://raw.githubusercontent.com/wiki/CandyMi/core_framework/images/cfadmin.png" height="20%" width="20%"/ >
</p>

> 欢迎您来到cf框架wiki首页!

## 介绍:

  * cf全称为: CoreFramework, 是一个基于libev的Lua网络开发框架. (以下简称cf)

  * cf使用lua脚本语言进行服务端业务逻辑开发, 在其内部实现了多种网络协议与第三方库用来帮助使用者进行项目原型的快速开发.

  * cf在底层网络、定时器封装自C语言编写的Libev网络库, 极大程度减少C语言使用者的重复学习成本.

  * cf的httpd内嵌websocket支持, 方便使用者在复用端口的同时也可以享受长连接编写的乐趣.

  * cf的C代码与lua封装的框架内部实现源码仅几千行，同时在源码包含了一系列中文注释方便大家阅读与code review.


## 优点:

  * 基于libev的高性能事件循环结合lua语言的开发效率, 极大程度的减少开发者的开发时间与学习成本;

  * cf实现了高性内的异步协程、定时器等库, 简化异步代码编写难度;

  * cf底层实现了自己的lua版的Socket(TCP与UDP), 支持IPv4与IPv6性能更高并且速度更快;

  * cf为socket添加了ssl支持(openssl/libressl), 在使用https等协议时不依赖第三方进行代理请求;

  * cf实现了lua版的非阻塞DNS解析与缓存, 解决了libev没有内置dns库的问题并优化缓存读取提升解析速度;

  * http协议基于目前业界最快的[picohttp](https://github.com/h2o/picohttpparser)解析器, 手动开启-msse4后速度更快;

  * [httpd](https://github.com/CandyMi/core_framework/wiki/httpd)库支持自动判断、多file上传、multi-part/form-data多参数上传;

  * 实现了非常实用的[httpc](https://github.com/CandyMi/core_framework/wiki/httpc)库, 非常方便请求第三方接口进行数据交互(支持自定义header); 并且支持多个请求并发执行, 同域名、端口链接复用减少http每次请求带来的连接消耗以此提升性能;

  * 实现了[Websocket](https://github.com/CandyMi/core_framework/wiki/ws)协议支持([RFC6455](https://tools.ietf.org/html/rfc6455)), 内置在[httpd](https://github.com/CandyMi/core_framework/wiki/httpd)库内部;

  * 内置redis/mqtt/stomp协议并实现了订阅/发布[MQ](https://github.com/CandyMi/core_framework/wiki/MQ)库使用更加简单、高效;

  * 包含了第三方数据交换格式解析库([json](https://github.com/CandyMi/core_framework/wiki/cjson)/[xml](https://github.com/CandyMi/core_framework/wiki/xml))等;

  * 集成了[admin](https://github.com/CandyMi/core_framework/wiki/admin)库并且内置[lua template](https://github.com/CandyMi/core_framework/wiki/template)模板语法,

  * 封装[Cache](https://github.com/CandyMi/core_framework/wiki/Cache)与[DB](https://github.com/CandyMi/core_framework/wiki/DB)库, 提供断线重连、连接池等基础设施;

  * 实现了SMTP协议的, 支持发送text/html[邮件](https://github.com/CandyMi/core_framework/wiki/Mail);

  * 提供了[crypt](https://github.com/CandyMi/core_framework/wiki/crypt)库, 并且内置了常见的加密与编码方式;

  * 提供了一份较为详细的[基准测试数据](https://github.com/CandyMi/core_framework/wiki/benchmark)用来打消您的顾虑;

  * 其它...


## 使用场景:

  cf的是一个非常轻量级的开发框架, 除去底层的基本本所需依赖库. 运行时仅需1M左右内存.

  cf由于其依赖库非常少, 能显著减少您的学习成本并且能非轻松的搭建自己的前、后端分离开发架构.

  cf由于其精巧的设计与高效的运行时与开发效率, 非常适合在一些基于对性能有一定要求的场景内使用.

  cf目前支持多种多样的使用场景:

  *  基于容器技术的微服务场景(swarm/kubernetes); —— 推荐

  *  游戏服务器的前端代理层; 	 —— 推荐

  *  内存/CPU资源较为紧缺的云服务器; —— 推荐

  *  对性能要求较高的无状态集群;    —— 推荐

  *  海量长连接([Websocket](https://github.com/CandyMi/core_framework/wiki/Websocket))Agent集群;  —— 推荐

  *  其它...

  你不仅可以在短时间内(time < 0.1s)就能启动一个制作好的[docker镜像](https://github.com/CandyMi/core_framework/wiki/Docker), 也可以在集群内部轻易地扩展多个部署副本.

  同时如果你的内存与CPU吃紧! 你可以考虑在不影响业务的情况下用cf进行开发, 也许它可以帮你减少原有的成本。


## 最后:

  如果你尝试使用它或正在使用它, 可以联系作者加入[Users](https://github.com/CandyMi/core_framework/wiki/Users).
