## CF使用的技术栈列表

	1. 网络层

	    1.1 TCP

	    1.2 UDP

	2. 协议

	    2.1 DNS

	    2.2 Websocket(server)

	    2.3 HTTP

	    2.4 MQTT(client)

	    2.5 MySQL

	    2.6 Redis

	3. 工具

	    3.1 Timer(定时器)

	    3.2 task(异步协程)

	    3.3 DB(MySQL封装)

	    3.4 Cache(Redis封装)

	4. 测试文件

	    script文件夹内

## cf项目结构介绍

	1. luaclib (cf 第三方与内置c库的路径)

	2. lualib  (cf 第三方与内置lua库的路径)

	3. script  (使用者的代码文件夹, main.lua文件味入口文件, 必须包含)

	4. src 	   (包含所有cf封装的核心文件)

	5. cfadmin cf框架启动文件, 编译完成后会自动生成