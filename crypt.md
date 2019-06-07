## crypt库

crypt库fork来自[此处](https://github.com/cloudwu/skynet/tree/master/lualib-src).

## 原fork的crypt库支持算法如下:

#### 1. hexencode 与 hexdecode;

#### 2. desencode 与 desdecode;

#### 3. base64encode 与 base64decode;

#### 4. dhexchange 与 dhsecret;

#### 5. hmac_hash、 hmac64 、 hmac64_md5 、xor_str;

#### 6. sha1 与 hmac_sha1;

#### 7. randomkey 与 hashkey;

## cf 0.3新增算法:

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
