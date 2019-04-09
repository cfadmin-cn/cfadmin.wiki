## cf 库

> cf库为作者将底层实现的一些方法封装后暴露到用户层使用, 请不要随意尝试直接导入底层API进行使用.

> cf库的API具体使用方法与后续产生的变更请在此进行查阅.

> cf库的导入方式为: ```local cf = require "cf"```

#### cf.fork(function)

> 创建一个由cf管理的协程, 协程会自行启动/结束/回收.(目前不支持手动停止并销毁, 如有业务需要请直接return). 此方法没有返回值.

#### cf.self()

> 返回当前上下文的协程对象.

#### cf.wait(cf_coroutine)

> 手动暂停/让出当前协程. 返回值由wakeup传递

#### cf.wakeup(cf_coroutine, ...)

> 手动唤醒指定协程. ...为传递给wait的返回值. wakeup本身没有返回值

#### cf.sleep(sleep_time)

> 将当前协程休眠sleep_time秒后继续运行. 此方法没有返回值.

#### cf.at(time, func)

> 创建一个循环定时器每time秒运行一次, 并且返回一个timer对象.
> timer可以使用stop方法停止定时器, 多次停止是无害的.

#### cf.timeout(time, func)

> 创建一个定超时器且运行一次, 并且返回一个timer对象.
> timer可以使用stop方法停止定时器, 多次停止是无害的.

#### cf.resolve(domain, version)

> 主动解析一个域名, version用来确认需要返回IPv6还是IPv4. 暂未实现(TODO)
