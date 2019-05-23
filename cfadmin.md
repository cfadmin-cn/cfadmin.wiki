## 快速体验cfadmin后台管理系统

  如题, 使用者不想管其它. 就想看看lua可以做的后台长什么样?

## 搭建步奏

### 1. docker run -tid -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456789 mysql:5.7

### 2. 使用MySQL GUI工具连接, 创建数据库 字符集都为 utf8, 数据库名称为:cfadmin. 导入admin/db/database.sql文件内容

### 3. docker run -tid  -p 8080:8080 -v {你的下载的cf存放的绝对路径}/script:/app/script candymi/cfweb

### 4. 打开localhost:8080/admin, 超级管理员账户、密码:admin.

### 5. 开始体验吧!
