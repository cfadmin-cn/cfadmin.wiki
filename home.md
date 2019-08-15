<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/CandyMi/core_framework/images/cfadmin.png" height="30%" width="30%"/ >
</p>
<p align="center">
  <a><img src="https://img.shields.io/badge/Author-CandyMi-red.svg"/></a>
  <a><img src="https://img.shields.io/static/v1?label=Language&message=Lua&color=blue"/></a>
  <a><img src="https://img.shields.io/static/v1?label=License&message=BSD&color=green"/></a>
  <a><img src="https://img.shields.io/static/v1?label=Support%20Platform&message=Linux/MacOSX/BSD/Windows&color=9cf"/></a>
</p>

## 介绍:

  `cf`全称为: CoreFramework. 一个基于Reactor事件驱动与协程的lua高性能网络框架, 目前主要面向HTTP Application开发.

  `cf`内置了几十种常见的开发库与常见的第三方协议, 目前在快速开发业务原型上有不可比拟的优势.

  `cf`内部主要实现了包括HTTP与HTTP Over Websoket协议的Server, 利用轻量级协程可以很轻松保持成千上万的长连接.

  `cf`的框架内部实现源码仅几千行，同时在源码包含了一系列中文注释方便大家阅读与`code review`.

## 优点:

  * `cf`实现了高性内的异步协程、定时器等库用于简化异步代码编写难度;

  * `cf`底层重新实现了跨平台的`Lua Socket`(`TCP`与`UDP`), 支持`IPv4`与`IPv6`性能更高并且速度更快;

  * `cf`为`socket`添加了`ssl`支持`(openssl`/`libressl`), 在使用https等协议时不依赖第三方进行代理请求;

  * `cf`实现了`lua`版的非阻塞`DNS`解析与域名解析缓存, 解决了没有内置dns库的问题并优化缓存读取提升解析速度;

  * http协议基于目前业界最快的[picohttp](https://github.com/h2o/picohttpparser)解析器, 手动开启-msse4后速度更快;

  * [httpd](https://github.com/CandyMi/core_framework/wiki/httpd)库支持自动判断、多file上传、multi-part/form-data多参数上传;

  * 实现了非常实用的[httpc](https://github.com/CandyMi/core_framework/wiki/httpc)库, 非常方便请求第三方接口进行数据交互(支持自定义header); 并且支持多个请求并发执行, 同域名、端口链接复用减少http每次请求带来的连接消耗以此提升性能;

  * 实现了[Websocket](https://github.com/CandyMi/core_framework/wiki/ws)协议支持([RFC6455](https://tools.ietf.org/html/rfc6455)), 内置在[httpd](https://github.com/CandyMi/core_framework/wiki/httpd)库内部;

  * 内置redis/mqtt/stomp协议并实现了订阅/发布[MQ](https://github.com/CandyMi/core_framework/wiki/MQ)库使用更加简单、高效;

  * 包含了第三方数据交换格式解析库([json](https://github.com/CandyMi/core_framework/wiki/cjson)/[xml](https://github.com/CandyMi/core_framework/wiki/xml))/[protobuf](https://github.com/CandyMi/core_framework/wiki/protobuf)/[msgpack](https://github.com/CandyMi/core_framework/wiki/msgpack)等;

  * 集成了[admin](https://github.com/CandyMi/core_framework/wiki/admin)库并且内置[lua template](https://github.com/CandyMi/core_framework/wiki/template)模板语法,

  * 封装[Cache](https://github.com/CandyMi/core_framework/wiki/Cache)与[DB](https://github.com/CandyMi/core_framework/wiki/DB)库, 提供断线重连、连接池等基础设施;

  * 实现了SMTP协议的, 支持发送text/html[邮件](https://github.com/CandyMi/core_framework/wiki/Mail);

  * 提供了[crypt](https://github.com/CandyMi/core_framework/wiki/crypt)库, 并且内置了24种常见的加密与编码方式;

  * 其它...


## 使用场景:

  cf目前支持多种多样的使用场景:

  *  基于容器技术的微服务场景(`Swarm`/`Kubernetes`); —— 推荐

  *  游戏服务器的前端代理层; 	 —— 推荐

  *  内存/CPU资源较为紧缺的云服务器; —— 推荐

  *  对性能要求较高的无状态集群;    —— 推荐

  *  海量长连接([Websocket](https://github.com/CandyMi/core_framework/wiki/Websocket))Agent集群;  —— 推荐

  *  其它...

  你不仅可以在短时间内(time < 0.1s)就能启动一个制作好的[docker镜像](https://github.com/CandyMi/core_framework/wiki/Docker), 也可以在集群内部轻易地扩展多个部署副本. 如果你的内存与CPU资源都非常紧张! 那么不妨考虑在不影响业务的情况下使用cf进行开发, 也许它可以有效帮助你减少一些成本。

## 基准

  一份较为详细的[基准测试](https://github.com/CandyMi/core_framework/wiki/benchmark)来帮助您初步了解`cf`的优点.

## 最后:

  如果你尝试使用它或正在使用它, 所有遇到的问题都可以在[这里](https://github.com/CandyMi/core_framework/issues)寻求帮助.

  如果您想让其它人知道您在使用`cf`, 可以联系作者加入[Users](https://github.com/CandyMi/core_framework/wiki/Users).
