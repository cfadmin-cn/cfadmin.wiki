
### 一. 确认您使用的操作系统

>	cf支持以下操作系统:

	1. linux;

	2. macosx;

	3. bsd like;


### 二. 确认cf的依赖库

>	cf依赖的第三方库:

	1. libev > 4.24

	2. ssl(openssl/libressl) > 1.0.1

	3. jemalloc/tcmalloc(可选(默认未使用), 建议长期运行的程序手动修改一下相关makefile开启) > 5.0.0

	4. lua > 5.3

### 三. 开始安装

#### cf使用以下命令进行安装:

		1. make build

		2. make rebuild

#### Linux

	如遇找不到动态库, 请将下列命令加入到/etc/profile结尾处.

	```bash
	# 增加/usr/local/include头文件查找目录
	C_INCLUDE_PATH=/usr/local/include:$C_INCLUDE_PATH
	# 增加/usr/local/lib头文件查找目录
	LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
	```

	运行source /etc/profile命令, 如无错误则可以继续编译了.

	FreeBSD:

	如遇找不到动态库, 请将下列命令加入到/etc/profile结尾处.

	```bash
	# 增加/usr/local/include头文件查找目录
	export C_INCLUDE_PATH="/usr/local/include"
	# 增加/usr/local/lib头文件查找目录
	export LIBRARY_PATH="/usr/local/lib"
	```

	运行source /etc/profile命令, 如无错误则可以继续编译了.

>	cf使用```make clean```清除编译后生成的.o与.so文件.

>	温馨提示:

	1. 如果您在安装cf时的用户不是root, 请再命令之前加上```sudo```.

	2. 编译```lua```必须不管使用```make linux```还是```make freebsd```, 请再最后加上"MYCFLAGS=-fPIC".

### 四. 遇到的问题

>	如果您在安装或使用时遇到一些问题无法解决, 请参考[Q&A](https://github.com/CandyMi/core_framework/wiki/QA)获得帮助.
