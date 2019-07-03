
## 支持的操作系统

  目前仅在下面的操作系统上进行编译、运行测试:

  * linux;

  * macosx;

  * bsd like;

  如果您使用到不是上述内核的操作系统, cf可能无法正常编译运行.

## 确认所需依赖库

  * libev(>4.24)

  * lua(>=5.3)

  * openssl/libressl(支持SSLv3与TLS)

## 安装方法

  推荐开发者在宿主机上自行编译依赖库与框架, 这通常情况下会让其运行的更加流畅并且调试代码非常便利.

  当我们将框架代码文件下载到本地后需要配置一系列依赖才能让它正确的进行编译, 这些依赖库通常存在于大部分系统的包管理工具内.

  框架提供了`build.sh`脚本文件自动安装`lua5.3`与`libev4.25`依赖, 但是很不幸的是脚本的依赖安装需要包管理工具安装执行依赖库.

  如果您使用的是Linux操作系统, 可以通过系统自带的包管理工具(apt/yum)安装. 如果您使用的是OSX或者BSD, 那么(brew/pkg)等工具是您唯一的选择.

  * libtool

  * aotomake、autoconf

  * gcc、clang

  * make

  * readline-devel

  * git

  * openssl-devel

#### 1. 利用Build.sh安装

  使用`sh build.sh`命令进行安装, 它会创建一个`build`目录并自动下载`libev 4.25`与`lua 5.3.5`并进行编译. 执行完毕后会自动删除下载到文件.

  这种执行模式是固定的. 当您需要一个稳定的版本不跟进`cf`的最新分发版的时候, 这通常会让您`fork`的一个分支处于一个较为稳定的状态.

  如果执行过程一切进展顺利, 头文件与库文件会自动放到`/usr/local/lib`与`/usr/local/include`. `cf`在运行的时候会自动找到它们.

  反之, 您需要再看一次上面的建议并且排查是否漏过了某些库文件的安装. 这在网络通畅的环境下, 一般构建速度是比较快的.

  当构建完成, 我们就可以开始编译框架源码了. 你有以下几个命令可选:

  * `make build`, 使用这个命令将会开始逐步编译cf内的源码、内置库、第三方库.

  * `make clean`, 清除之前编译过后的产生的可执行文件与动态库文件.

  * `make rebuild`, 使用这个命令将会清除之前编译过后产生的可执行文件与动态库文件并且重新编译一次; 效果等同于`make clean && make build`.

  当您运行`make build`之后, 如果遇见错误将会指出错误产生的原因. 如无错误, 在当前根目录下将会出现`./cfadmin`可执行文件.

#### 2. 自行依赖

  如果您选择自行安装所有依赖, 作者对您本身的能力予以肯定. 安装开发环境是一个苦力活, 但是也是开发者所必须历经的一个步奏.

  编译安装通常情况好处包含但不限于:

  * 优化框架运行时.

  * 定制化依赖库版本.

  你需要按照前面提到过的最小依赖版本自行下载`libev`与`lua`, 这通常需要自行到相关软件的社区网站进行下载.

  编译`libev`的步奏如下:

  1. 运行`sh autogen.sh`, 这个脚本会根据当前系统环境生成配置脚本.

  2. 运行`./configure --prefix=/usr/local`, 脚本开始检查系统环境并且生成`makefile`文件.

  3. 运行`make && make install`, 编译`libev`并且将编译完成库文件与头文件放置到`/usr/local`相关目录下.

  编译`lua`的步奏很简单! 首先运行`make`命令, 他就会列出目前支持的编译系统环境. 通常如下所示:

  ```bash
  Please do 'make PLATFORM' where PLATFORM is one of these:
   aix bsd c89 freebsd generic linux macosx mingw posix solaris
  See doc/readme.html for complete instructions.
  ```

  在找到合适您的环境后, 使用`make PLATFORM MYCFLAGS=-fPIC && make install`命令进行编译与安装.

  这样会让依赖库具有动态链接库的符号导出性质, 框架需要这样的性质导出符号让`libcore.so`能自动链接其它"动态库".

  如果编译出现问题, 通常是缺少`readline`的问题. 您可以通过系统包管理工具安装`readline`后重新执行上述命令即可.

## 安装依赖期间产生的编译器警告

  这样的警告一般情况下是无害的. 受限于不同的编译器实现, 警告的消除通常难以避免.

## 为框架定制内存分配器

  cf框架使用系统默认的内存分配器, 这通常情况下能运行的较为稳定. 但是这样也是难以抵挡一些`geeker`对定制化的需求.

  cf框架内部适配了业内较为知名度一些内存分配器, 如: `jemalloc`、`tcmalloc`. 经过简单的测试, 实际运行效果在`5%~10%`之间浮动.

  cf框架默认情况下没有开启, 这需要您拥有自行定制框架的`makefile`的能力. cf的`makefile`是以最简单易懂的方式编写, 所以修改非常简单.

## 其它问题

如果您在安装或使用时遇到一些问题无法解决, 请参考[Q&A](https://github.com/CandyMi/core_framework/wiki/QA)获得帮助. -->
