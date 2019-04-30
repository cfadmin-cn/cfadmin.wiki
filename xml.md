## xml2lua库

xml2lua库fork来自[此处](https://github.com/manoelcampos/xml2lua)

## xml2lua

  为了简化xml2lua由于结构问题, 作者将xml2lua转移到了xml2lua文件夹内并且封装了最精简的api用于日常使用.

  这样的好处是不用面对xml2lua无wiki的问题, 引用就使用.

#### xml2lua 导入

----

  示例: ```local xml2lua = require "xml2lua"```

#### xml2lua 读取xml配置文件

---

  示例: ```local table = xml2lua.load(file_path)```

#### xml2lua 解析xml字符串

---

  示例: ```local table = xml2lua.parser(xml_string)```

#### 如何使用xml2lua 原生api

  0.2及之前的版本需要用xml2lua的原始API.

  0.2之后的版本在导入到时候增加```xml2lua```的头部路径, 面对上述API即可.
