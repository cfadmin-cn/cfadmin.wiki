## DB库

  DB库仅是mysql client库的一个lua实现封装, 在初始化后即可在任何地方引用.

  DB库内部封装了一个简单的连接池, 方便大家在使用的时候无需手动管理MySQL session生命周期.

  DB库有自动的断线、超时重连机制, 但这仅限于底层网络出现抖动时保证session重连(超过连接次数将会抛出异常).

---

#### DB:new(opt)

  opt参数是一个lua table. 请根据实际情况传入如下字段:

  	1. host = '你的mysql主机名或ip地址'

  	2. port = 3306, mysql主机端口

  	3. user = '用于连接mysql的用户'

  	4. password = '用于连接mysql的密码'

  	5. database = 'use db', 可选(optional)

    6. charset = 'utf8', 可选(optional)

  ```lua
  local DB = require "DB"
  local db = DB:new({
    host = 'localhost',
    port = 3306;
    username = 'root',
    username = 'password',
    database = 'mysql',
    charset = 'utf8mb4', -- 默认为utf8, 请确保此致与table encoding一致, 否则可能会出现插入乱码的情况.
    max = 100, -- 不建议超过这个数
  })
  ```

  此方法的返回值为一个db对象.

#### db:connect()

  在使用DB的new方法创建对象后使用db:connect() 进行连接. 连接成功后初始化完成.

  ```lua
  local DB = require "DB"
  local db = DB:new({
    host = 'localhost',
    port = 3306;
    username = 'root',
    username = 'password',
    database = 'mysql'
  })
  local ok = db:connect()
  if not ok then
    return print("DB连接失败")
  end
  print("DB连接成功")
  ```

  此方法在连接成功后返回true.

#### db:select(fields)

  DB初始化完成后即可使用, 否则会提示使用者先初始化.

  db:select方法返回一个SQL查询对象, 内置了一些SQL Select语句所需方法; 方便使用者使用面相对象的语法写出漂亮的SQL语句;

  使用示例:
  ```lua
  local ret, err = db:select({"id", "name", "user", "passwd"})
  	:from({"user"})
  	:where({
  		{"id", "!=", "0"},
  		"AND",
  		{"id", ">=", "1"},
  		"OR",
  		{"user", "!=", "admin"},
  		"AND",
  		{"user", "=", "admin"},
  		"OR",
  		{"user", "IS", "NOT", "NULL"},
  		"AND",
  		{"user", "IS", "NULL"},
  		"AND",
  		{"user", "IN", {1, 2, 3, 4, 5}},
  		"AND",
  		{"user", "NOT", "IN", {1, 2, 3, 4, 5}},
  		"AND",
  		{"user", "BETWEEN", {1, 100}},
  		"AND",
  		{"user", "NOT", "BETWEEN", {1, 100}},
  	})
  	:groupby('id')      -- (optional) groupby({"name", "user"})
  	:orderby("id")      -- (optional) orderby({"name", "user"})
  	:asc()              -- (optional) or desc()
  	:limit(1)           -- (optional) limit("1") limit(1, 100)
  	:execute()          -- (must have) 最后加上这个方法才会真正执行
  ```

	此方法有2个返回值:

    1. ret, ret为结果集(list)或者nil;

    2. err, ret为nil时err错误信息(string), 否则err为select附带信息;

#### db:update(db_name)

  DB初始化完成后即可使用, 否则会提示使用者先初始化.

  db:update方法返回一个SQL更新对象, 内置了一些SQL Update语句所需方法; 方便使用者使用面相对象的语法写出漂亮的SQL语句;

  ```lua
  	local ret, err = db:update("user")
  		:set({
  			{"name", "=", "管理员"},
  			{"user", "=", "Administrator"},
  			{"passwd", "=", "Administrator"},
  		})
  		:where({
  			{"id", "<=", 1},
  		})
  		:limit(1)
  		:execute()
  ```

  此方法有2个返回值:

    1. ret, ret为结果集(list)或者nil;

    2. err, ret为nil时err错误信息(string), 否则err为update附带信息;

#### db:insert(db_name)

  DB初始化完成后即可使用, 否则会提示使用者先初始化.

  db:insert方法返回一个SQL更新对象, 内置了一些SQL Insert语句所需方法; 方便使用者使用面相对象的语法写出漂亮的SQL语句;

  ```lua
  	local ret, err = db:insert("user")
  		:fields({"name", "user", "passwd"})
  		:values({
  			{"candy", "root", "123456789"},
  			{"水果糖", "admin", "123456789"},
  		})
  		:execute()
  ```

  此方法有2个返回值:

    1. ret, ret为结果集(list)或者nil;

    2. err, ret为nil时err错误信息(string), 否则err为insert附带信息;

#### db:delete(db_name)

  DB初始化完成后即可使用, 否则会提示使用者先初始化.

  db:delete方法返回一个SQL更新对象, 内置了一些SQL Delete语句所需方法; 方便使用者使用面相对象的语法写出漂亮的SQL语句;

  ```lua
  	local ret, err = db:delete("user")
  		:where({
  			{"id", ">", 1},
  		})
  		:orderby("id")
  		:limit(1)
  		:execute()
  ```

  此方法有2个返回值:

    1. ret, ret为结果集(list)或者nil;

    2. err, ret为nil时err错误信息(string), 否则err为delete附带信息;

#### db:query(SQL)

  DB初始化完成后即可使用, 否则会提示使用者先初始化.

  db:query方法为了在上述四大标准查询语句无法满足需求时使用.

  db:query的参数SQL是一个字符串类型, 内部为原始SQL语句字符串且支持多行表示法, 如:
    ```lua
      db:query([[
      SELECT
        XXX,
        XXX,
        XXX,
      FROM mysql.user
      WHERE
        1 = 1
      ORDER BY id, name DESC
      LIMIT 0, 100
      ]])
    ```

  使用示例:

  ```lua
  db:query("show variables like 'wait_timeout'")
  ```

  db:query方法与mysql库原始的query方法不同之处在于db:query支持连接池、断线重连、自动生命周期管理.

## 其它

  DB库由class库创建而来. DB库仅作为数据库操作语句;

  DB库满足大部分日常SQL查询与联合查询相关使用;

  DB库的具体使用方法, 请参考```scrit/test_DB.lua```示例;

  DB库的charset编码表支持字段如下, 连接使用的charset属性请填写如下Key :
  
  ```lua
  local map = {
      _default  = 0,
      big5      = 1,
      dec8      = 3,
      cp850     = 4,
      hp8       = 6,
      koi8r     = 7,
      latin1    = 8,
      latin2    = 9,
      swe7      = 10,
      ascii     = 11,
      ujis      = 12,
      sjis      = 13,
      hebrew    = 16,
      tis620    = 18,
      euckr     = 19,
      koi8u     = 22,
      gb2312    = 24,
      greek     = 25,
      cp1250    = 26,
      gbk       = 28,
      latin5    = 30,
      armscii8  = 32,
      utf8      = 33,
      ucs2      = 35,
      cp866     = 36,
      keybcs2   = 37,
      macce     = 38,
      macroman  = 39,
      cp852     = 40,
      latin7    = 41,
      utf8mb4   = 45,
      cp1251    = 51,
      utf16     = 54,
      utf16le   = 56,
      cp1256    = 57,
      cp1257    = 59,
      utf32     = 60,
      binary    = 63,
      geostd8   = 92,
      cp932     = 95,
      eucjpms   = 97,
      gb18030   = 248
  }
  ```

## 注意

  1. DB封装到四大标准语句方法不可改变顺序, 否则将会抛出异常.

  2. 非query方法最后必须加上excute为最终执行语句, 否则sql将不会被最终执行.

  3. 如果在能力许可的情况下建议适用Query编写原始SQL语句(性能也会更好);

  4. MySQL8.0以上版本使用新版加密方式导致连接失败, 请手动更改支持为:```mysql_native_password```.
