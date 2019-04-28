## Cache库

  Cache库仅是redis client库的一个lua实现封装, 在初始化后即可在任何地方引用.

  Cache库内部封装了一个简单的连接池, 方便大家在使用的时候无需手动管理redis session生命周期.

  Cache库有自动的断线、超时重连机制, 但这仅限于底层网络出现抖动时保证session重连.

---

#### Cache:new(opt)

  使用new方法进行初始化, opt参数是一个lua table. 请根据实际情况传入如下字段:

  	1. host = 'redis server主机名或者ip地址'

  	2. port = 6379, redis server端口号

  	3. auth = '对应redis的auth' 可选(optional)

  	4. db = nil or 指定db(0), 可选(optional)

    5. max = 100 指定最大redis session连接数

  ```lua
  local Cache = require "Cache"
  local cache = Cache:new({
    host = 'localhost',
    port = 6379,
    auth = nil or 'your auth',
    db = nil or 0,
    max = 100, -- 不建议超过这个数
  })
  ```

#### 支持大部分的redis API

  一些常用的命令在```script/test_Cache.lua```示例中已经给出, 有兴趣的朋友可以进行参考使用.

  具体使用这里就不一一列举出来, 请大家自行参阅redis的相关[API文档](http://redisdoc.com/)并对照```test_redis.lua```进行学习.
