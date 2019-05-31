## 快速体验cfadmin后台管理系统

  如题! 使用者不想管其它, 就想1分钟内快速搭建cf后台! 我就看看它长什么样可以不?

  可以, 当然可以! 请按照如下步奏, 1分钟内立刻运行并且启动cfadmin.

## 快速搭建步奏

#### 1. 下载cf到指定文件夹

> git clone https://github.com/CandyMi/core_framework

#### 2. 进去core_framework/docker目录.

#### 3. 使用```docker-compose```命令一键启动cfadmin后台, 如果提示权限不足请使用```sudo```.

> ```docker-compose -f docker-compose-with-cfadmin.yaml up```

#### 5. 最后, 打开http://localhost:8080/admin, 如无特殊情况将会显示登录页面.

  ![登录](images/admin-login.png)

#### 6. 开始体验lua的后台管理系统吧! :)

  ![体验](images/admin-dashboard.png)

## 我有一些关于cfadmin的疑问?

#### Q1. 为什么启动期间cf会一直打印无法连接的错误日志呢?

  MySQL镜像在第一次启动的时候会进行一些初始化工作, 这些工作是MySQL启动之前必须要做的工作.

  而这些工作在完成之前会无法接受客户端的连接, 这期间需要cf不断尝试是否mysql完成.

  上述内容为MySQL官方镜像再docker hub上由叙述过的, 这里就不再多加赘述.

  有兴趣可以请移步docker hub上的[MySQL镜像地址](https://hub.docker.com/_/mysql)寻找参考答案.

#### Q2. 为什么多次/再次/重新启动后, cf会打印2次MySQL的报错提示日志呢?

  cf在运行之前会一致尝试进行初始化, 这个是写死再cfweb镜像之内的. 当然您可以使用替换文件大法来修改这个动作.

  这里需要说明的是: 多次执行初始化操作是无害的.

#### Q3. 我不小心错误删除了数据, 导致cfadmin出错了怎么办? 我想快速恢复并且mysql的数据不重要!

  可以使用```docker-compose -f docker-compose-with-cfadmin.yaml down```, 会清除当前用户数据(慎用).

  再次使用```docker-compose -f docker-compose-with-cfadmin.yaml up```就会重新建立干净的cfadmin.

#### Q4. 内部日期时间有问题怎么办?

  查看```docker-compose-with-cfadmin.yaml```文件, 文件注释有教您如何替换localtime来解决时区问题.

#### Q5. 为什么有时候启动的时候cf一直无法连接MySQL?

  这个问题cf作者测试docker-compose编排的时候在aws的ec2上遇到过的bug! 暂未找到原因.

## 我想更加深入了解admin怎么办？

  1. 看源码, 了解更多页面编写细节.

  2. 看[admin](https://github.com/CandyMi/core_framework/wiki/admin)文档, 一步一步进行二次开发.
