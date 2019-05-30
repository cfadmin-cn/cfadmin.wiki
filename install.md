
### 一. 确认您使用的操作系统

>	cf支持以下操作系统:

1. linux;

2. macosx;

3. bsd like;


### 二. 确认cf的依赖库

>	cf依赖的第三方库:

* libev > 4.24

* ssl(openssl/libressl) > 1.0.1

* jemalloc/tcmalloc(可选(默认未使用), 建议长期运行的程序手动修改一下相关makefile开启) > 5.0.0

* lua >= 5.3

### 三. 开始安装

#### cf使用以下命令进行安装:

* make build

* make rebuild

* make clean

#### Linux

如遇找不到动态库, 请将下列命令加入到~/.bash_profile或/etc/profile结尾处.

```bash
# 增加/usr/local/include头文件查找目录
export C_INCLUDE_PATH=/usr/local/include:$C_INCLUDE_PATH
# 增加/usr/local/lib头文件查找目录
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```

重新连接ssh之后再次尝试编译, 如无错误则可以继续编译了.

#### FreeBSD:

如遇找不到动态库, 请将下列命令加入到/etc/csh.cshrc或/etc/profile结尾处.

```bash
## 如果您在BSD下使用bash, 请使用下列命令.

# 增加/usr/local/include头文件查找目录
export C_INCLUDE_PATH="/usr/local/include"
# 增加/usr/local/lib头文件查找目录
export LIBRARY_PATH="/usr/local/lib"
```

```bash
## 如果您在BSD下使用csh/zsh, 请使用下列命令.

# 增加/usr/local/include头文件查找目录
setenv C_INCLUDE_PATH "/usr/local/include"
# 增加/usr/local/lib头文件查找目录
setenv LIBRARY_PATH "/usr/local/lib"
```

重新连接ssh之后再次尝试编译, 如无错误则可以继续编译了.

### 四、温馨提示:

* 如果您在安装cf时的用户不是root, 请再命令之前加上```sudo```.

* 编译```lua```必须不管使用```make linux```还是```make freebsd```, 请再最后加上"MYCFLAGS=-fPIC".

### 五、 遇到的问题

如果您在安装或使用时遇到一些问题无法解决, 请参考[Q&A](https://github.com/CandyMi/core_framework/wiki/QA)获得帮助.
