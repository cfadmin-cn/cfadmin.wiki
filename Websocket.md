## Websocket使用指南

  cf提供了websocket client与server库, 具体API使用请参考[Websocket API](https://github.com/CandyMi/core_framework/wiki/ws.md)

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
