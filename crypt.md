## crypt库

crypt库fork来自[此处](https://github.com/cloudwu/skynet/tree/master/lualib-src). cf仅对其文件进行合并方便编译.

目前支持的相关算法如下:

  ```lua
	"hashkey", "randomkey",
	"desencode", "desdecode",
	"hexencode", "hexdecode",
	"hmac64", "hmac64_md5",
	"dhexchange", "dhsecret",
	"base64encode", "base64decode",
	"sha1", "hmac_sha1",
	"hmac_hash", "xor_str",
  "crc32", "crc64"
  ```

## API导入方式

>   ```local crypt = require "crypt"```
