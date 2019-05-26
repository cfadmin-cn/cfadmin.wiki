## 快速体验cfadmin后台管理系统

  如题! 使用者不想管其它, 就想1分钟内快速搭建cf后台! 我就看看它长什么样可以不?

  可以, 当然可以! 按照如下搭建步奏7步走, 网速快的人30秒就能搞定! :)

## 快速搭建步奏

#### 1. 下载cf到指定文件夹

> git clone https://github.com/CandyMi/core_framework

#### 2. 使用Docker快速启动MySQL

> docker run -tid -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456789 mysql:5.7

#### 3. 使用MySQL GUI工具创建数据库名称为:cfadmin, 字符集都为 utf8. 然后导入lualib/admin/db/database.sql文件内容

  ![导入SQL文件](images/sql-import.png)

#### 4. 修改test_cfadmin.lua文件, 将DB的host、port、username、 password一一对应.

```lua
local db = DB:new({
	host = '10.0.0.16',
	port = 3306,
	username = 'root',
	password = '123456789',
	charset = 'utf8',
	database = 'cfadmin',
	max = 100,
})
```

#### 5. 进入刚刚下载的cf项目目录, 按照实际情况修改main.lua启动文件. 最后使用如下命令启动cf容器.

```bash
[candy@MacBookPro:~/Documents/core_framework] $ docker run -ti -p 8080:8080 -v `pwd`/script/main.lua:/app/script/main.lua candymi/cfweb

[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /admin - GET - 200 - req_time: 0.000994/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /css/font.css - GET - 200 - req_time: 0.000350/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /css/xadmin.css - GET - 200 - req_time: 0.000435/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /css/login.css - GET - 200 - req_time: 0.000292/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /lib/layui/layui.js - GET - 200 - req_time: 0.000333/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /lib/layui/css/layui.css - GET - 200 - req_time: 0.001319/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /images/bg.png - GET - 200 - req_time: 0.000344/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /css/login.css - GET - 200 - req_time: 0.000313/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /images/aiwrap.png - GET - 200 - req_time: 0.000469/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /lib/layui/lay/modules/form.js - GET - 200 - req_time: 0.000587/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /lib/layui/lay/modules/layer.js - GET - 200 - req_time: 0.001181/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /lib/layui/css/modules/layer/default/layer.css?v=3.1.1 - GET - 200 - req_time: 0.001307/Sec
[2019/05/23 16:16:15] - 172.17.0.1 - 172.17.0.1 - /favicon.ico - GET - 200 - req_time: 0.001782/Sec
[2019/05/23 16:16:18] - 172.17.0.1 - 172.17.0.1 - /api/login - POST - 200 - req_time: 0.006404/Sec
[2019/05/23 16:16:19] - 172.17.0.1 - 172.17.0.1 - /admin/dashboard?token=525C5051585158515E505355475F555E55 - GET - 200 - req_time: 0.004833/Sec
[2019/05/23 16:16:19] - 172.17.0.1 - 172.17.0.1 - /admin/dashboard - GET - 200 - req_time: 0.029524/Sec
[2019/05/23 16:16:19] - 172.17.0.1 - 172.17.0.1 - /css/font.css - GET - 200 - req_time: 0.000297/Sec
[2019/05/23 16:16:19] - 172.17.0.1 - 172.17.0.1 - /css/xadmin.css - GET - 200 - req_time: 0.000334/Sec
[2019/05/23 16:16:19] - 172.17.0.1 - 172.17.0.1 - /lib/layui/layui.js - GET - 200 - req_time: 0.000314/Sec
```

#### 6. 使用浏览器打开localhost:8080/admin, 超级管理员账户、密码:admin.

  ![登录](images/admin-login.png)

#### 7. 开始体验lua的后台管理系统吧! :)

  ![体验](images/admin-dashboard.png)


## 我想更加深入了解admin怎么办？

  1. 看源码, 了解更多页面编写细节.

  2. 看[admin](https://github.com/CandyMi/core_framework/wiki/admin)文档, 一步一步进行二次开发.
