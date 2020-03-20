## 运行

  `cf`框架在整体构建完毕后会在项目根目录产生一个可执行文件: `cfadmin`, 它会根据当前目录环境执行对应的入口文件(`script/main.lua`).

## 命令与参数

  目前最新的`master`分支已经支持Usage, 输入`./cfadmin -h`即可查看命令行启动参数:

```bash
cfadmin System  : Apple(4.2.1 Compatible Apple LLVM 11.0.0 (clang-1100.0.33.8))

cfadmin Version : 1.0

cfadmin Usage: ./cfadmin [options]

      -h <None>         "Print cfadmin usage."

      -d <None>         "Make cfadmin run in daemon mode."

      -e <FILENAME>     "Specify lua entry file name."

      -p <FILENAME>     "Specify the process Pid write file name."
```

  * `-h`参数表示查看Usage.

  * `-d`(可选)参数表示将`cfadmin`后台执行, 否则将会在前台运行.

  * `-e`(可选)指定入口文件, 如果不指定则默认为:`script/main.lua`.

  * `-p`(可选)指定进程pid写入文件, 如果不指定则默认为:`cfadmin.pid`.

  `cfadmin`的所有命令行参数都是可选的, 大家可根据实际情况使用!

## 命令与选择

  `cf`默认情况下会将日志输出在`stdout`. 在开发与测试期间通常会前台运行, 这样无论是打印日志还是定位问题都会变得较为简单.

  如果您将`cf`放置在容器内部, 前台运行通常会是一个比较好的选择. 有利于贴合容器日志生态, 合理配合日志收集器做集中式日志检索与管理.

  如果您将`cf`放置到原生系统下, 建议将`cf`至于后台运行.
