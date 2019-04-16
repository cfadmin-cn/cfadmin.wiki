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

			2.7 SMTP

	3. 库

		  3.1 cf (协程/定时器)

			3.2 system

			3.3 Cache

			3.4 DB

			3.5 MQ

			3.6 xml/json

			3.7 template

			3.8 email

	4. 测试文件

	    script文件夹内

## cf项目结构介绍

	1. luaclib (cf 第三方与内置c库目录)

	2. lualib  (cf 第三方与内置lua库的目录)

	3. script  (代码文件夹, 必须包含script/main.lua文件为入口文件)

	4. src 	   (包含所有cf的C源码核心文件)

	5. cfadmin cf框架启动文件, 编译完成后会自动在当前文件夹的根目录生成
