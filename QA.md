Q1. linux下链接lua出错

    A. 请重新编译并且使用make linux MYCFLAGS=-fPIC宏.

Q2. 运行的时候提示找不到动态链接库。

    A. 请使用export 将/usr/local/lib导入到LD_LIBRARY_PATH内.

Q3. linux自己编译的openssl/libressl即使添加到/usr/local/include也提示找不到头文件

    A. 最简单的办法是使用yum/apt等包管理工具安装openssl-devel开发包, 然后尝试重新make rebuild编译;

Q5. make rebuild/build未报错, 但是提示找不到libcore.so或load libcore.so出错.

    A. 请使用sudo make rebuild/build 增加加权限, 因为libcore.so需要安装到相关目录下.

Q6. 关于使用-d参数后台运行后, 一次读取海量数据(size > ulimit -s)后可能造成的崩溃(coredump)的情况.

    A. 默认情况下Linux/BSD/Unix/Mac等操作系统的2M(2048)-8M(8192)不等, 可以考虑建议手动修改一下limits.d/launched改为32M(32768).
       请注意: 这不是一个bug! 虽然你90%的情况下不会遇到这个问题. 如果想知道为什么, 建议看一下ltcp.c的实现.

Q7. 其它错误

    A. 请提issues或者邮箱知会作者