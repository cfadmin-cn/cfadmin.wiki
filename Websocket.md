## 介绍

>	Websocket什么? WebSocket是一种在单个TCP连接上进行全双工通信的协议。WebSocket通信协议于2011年被IETF定为标准RFC 6455，并由RFC7936补充规范。WebSocket API也被W3C定为标准。

> WebSocket使得客户端和服务器之间的数据交换变得更加简单，允许服务端主动向客户端推送数据。在WebSocket API中，浏览器和服务器只需要完成一次握手，两者之间就直接可以创建持久性的连接，并进行双向数据传输。

## API

  cf提供了websocket client与server库

    1. server库内置在httpd内部, 仅需注册ws处理类即可.

    2. client库需要提供连接地址、端口进行连接.

### websocket server

  首先, 创建一个
  ```lua
  local class = require "class"
  local ws = class('ws')
  ```

#### 1. ws:ctor(opt)

  初始化ws handle. opt是一个teble由httpd server初始化ws对象交给使用者.

  此方法在on_open方法之前被调用, 用于进行一些初始化或预处理操作.

  ```lua
  function ws:ctor (opt)
    self.ws = opt.ws             -- websocket对象
    self.send_masked = false     -- 掩码(默认为false, 不建议修改或者使用)
    self.max_payload_len = 65535 -- 最大有效载荷长度(默认为65535, 不建议修改或者使用)
  end
  ```

#### 2. ws:on_open()

  当有客户端连接后, 此方法会被调用.

  此方法同ctor, 但是可以用作注册MQ监听等.

  ```lua
  function websocket:on_open()
    self.timer = cf.at(0.01, function ( ... ) -- 定时器
        self.count = self.count + 1
        self.ws:send(tostring(self.count))
    end)
  end
  ```

#### 3. ws:on_message(data, type)

  此方法在有用户发送text/binary数据的时候被回调.

  data是playload, type是一个boolean类型变量, true为binary类型, 否则为text类型.

  ```lua
  function websocket:on_message(data, typ)
      print('on_message', self.ws, data)
      self.ws:send('welcome')
      -- self.ws:close(data)
  end
  ```

#### 4. ws:on_error(error)

  此方法在发生协议错误的时候会被回调.

  error是错误信息.

  ```lua
  function websocket:on_error(error)
      print('on_error:', error)
  end
  ```

#### 5. ws:on_close(data)

  此方法在连接关闭时回调. data为发送过来到数据, 可能为nil.

  无论是server还是client关闭连接都将会回调, 此方法通常用于清理数据.

  ```lua
  function websocket:on_close(data)
      if self.timer then -- 清理定时器
        print("清理定时器")
        self.timer:stop()
        self.timer = nil
      end
  end
  ```

### websocket client 连接

  创建一个websocket-client对象.

  ```lua
  local wc = require "protocol.websocket.client"
  -- local w = wc:new {url = "wss://[::1]/ws"}
  -- local w = wc:new {url = "wss://[::1]:8080/ws"}
  local w = wc:new {url = "ws://localhost:8080/ws"}
  ```

#### 1. w:connect()

  此方法用于创建websocket client对象后连接至url指定的server端.

  此方法返回为true时连接成功, 否则err为失败原因.

  ```lua
  local ok, err = w:connect()
  if ok then
    return print(err)
  end
  print("连接成功")
  ```

#### 2. w:set_timeout(timeout)

  此方法用于给client库设置最大recv等待时间. 默认情况下会一直等待.

  ```lua
  w:set_timeout(30)
  ```

#### 3. w:ping(data)

  此方法用于给server端发送ping.

  data为字符串类型payload.

  ```lua
  w:ping('ping')
  ```

#### 4. w:pong(data)

  此方法用于给server端发送pong.

  data为字符串类型payload.

  ```lua
  w:pong('pong')
  ```

#### 5. w:recv()

  此方法用来获取服务端的发送的数据.

  此方法返回data, typ; data为服务端发送的数据, typ为命令类型(text/binary/ping/pong等等).

  ```lua
  while 1 do
    local data, typ = w:recv()
    if not data then
      return w:close()
    end
    print(data, typ)
  end
  ```

#### 6. w:send(data, binary)

  此方法用于给server端发送数据.

  data为字符串类型payload, binary是一个boolean类型变量, true为binary类型, 否则为text类型.

  ```lua
  -- w:send('hello world', true)
  w:send('hello world')
  ```

  注意: 请不要对w对象进行异步数据发送. 如:

  ```lua
  local cf = require "cf"
  while 1 do
    local data = w:recv()
    if not data then
      return w:close
    end
    cf.fork(function ()
      w:send(data)
    end)
  end
  ```

  这可能会导致不可预料的错误出现.

#### 7. w:close()

  任何情况下, 加入您不再使用client对象时, 请用此命令关闭.

## server handle使用示例

>	cf的websocket协议层实现将其作为一种升级协议内嵌到httpd库内. 所以, 当您使用httpd库的时候即可很方便的使用websocket.

> 	首先, 我们根据[cf web的初始化与使用](https://github.com/CandyMi/core_framework/wiki/QuickStart)最后的示例, 在```script/main.lua```文件内添加一段代码:

  ```lua
  app:ws('/ws', require 'ws')
  ```

>	然后我们在```script```目录建立一个```ws.lua```文件, 在其内部添加如下代码:

```lua
local class = require "class"
local cf = require "cf"
local json = require "json"
local websocket = class("websocket")

function websocket:ctor(opt)
    self.ws = opt.ws             -- websocket对象
    self.send_masked = false     -- 掩码(默认为false, 不建议修改或者使用)
    self.max_payload_len = 65535 -- 最大有效载荷长度(默认为65535, 不建议修改或者使用)
    self.timeout = 15            -- 默认为一直等待, 非number类型会导致异常.
    self.count = 0
end

function websocket:on_open()
    print('on_open')
    self.timer = cf.at(0.01, function ( ... ) -- 定时器
        self.count = self.count + 1
        self.ws:send(tostring(self.count))
    end)
end

function websocket:on_message(data, typ)
    print('on_message', self.ws, data)
    self.ws:send('welcome')
    -- self.ws:close(data)
end

function websocket:on_error(error)
    print('on_error', self.ws, error)
end

function websocket:on_close(data)
    print('on_close', self.ws, data)
    if self.timer then -- 清理定时器
      print("清理定时器")
      self.timer:stop()
      self.timer = nil
    end
end

return websocket
```

## client 使用示例

> 首先导入wc库, 然后初始化一url后进行连接. url支持ipv6与ipv4或者hostname方式.

> 示例代码在```script/test_wsclient.lua```.

```lua

local wc = require "protocol.websocket.client"
-- local w = wc:new {url = "wss://[::1]/ws"}
-- local w = wc:new {url = "wss://[::1]:8080/ws"}
local w = wc:new {url = "ws://localhost:8080/ws"}
local ok, ret = w:connect()
if not ok then
	return print(ok, ret)
end

w:ping('ping')

print(w:recv())

while 1 do
	local data, typ = w:recv()
	print(data, typ)
	if not data then
		break
	end
end

w:close()
```
