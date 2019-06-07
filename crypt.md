## crypt库

crypt库fork来自[此处](https://github.com/cloudwu/skynet/tree/master/lualib-src). cf仅对其文件进行合并方便编译.

## 原fork库支持算法

  支持的相关算法如下:

```lua
"hashkey", "randomkey",
"desencode", "desdecode",
"hexencode", "hexdecode",
"hmac64", "hmac64_md5",
"dhexchange", "dhsecret",
"base64encode", "base64decode",
"sha1", "hmac_sha1",
"hmac_hash", "xor_str",
```

## 新增算法.

#### 1. crc32(string)

  此方法返回一个经过crc32计算过的校验值

#### 2. crc64(string)

  此方法返回一个经过crc64计算过的校验值

#### 3. sha256(string)

  此方法返回一个经过sha256的值

#### 4. hmac_sha256(key, text)

  此方法返回一个经过hmac_sha256计算(key与text)的值

## API导入方式

>   ```local crypt = require "crypt"```
