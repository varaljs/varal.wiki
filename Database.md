## Database 数据库

Varal 提供了 [varal-rds](https://github.com/varaljs/varal-rds) 模块为 MySQL & PostgreSQL 两个关系型数据库提供了简单便捷的 API

#### 安装与使用

```bash
npm install varal-rds --save
npm install mysql2 --save //可选
npm install pg --save //可选
```

配置 `config/config.js` 文件：

```javascript
const rds = require('varal-rds').varal;

module.exports = {
    mysql: {
        user: 'root',
        password: '123456',
        database: 'test'
    },
    plugins: [
        {
            name: 'app.mysql',
            singleton: true,
            // 第一个参数指定使用 mysql 驱动，可选值为 ‘mysql’, 'pg'
            // 第二个参数指定了加载 app.config 中的哪个属性作为配置
            concrete: rds('mysql', 'mysql')
        }
    ]
};
```

使用：

```javascript
server.get('test', async app => {
    const mysql = app.make('app.mysql');
    const res = await mysql.table('user').get();
    app.json(res);
});
```


#### 配置选项

常用配置项：

```javascript
{
    host: 'localhost',
    port: 3306,
    user: 'root',
    password: '123456',
    database: 'test',
    pool: true // 使用连接池
}
```

详情请参考 [mysqljs/mysql](https://github.com/mysqljs/mysql) 与 [node-postgres](https://node-postgres.com/)

#### 实例方法：

***async* connect()**

使用连接池时，返回一个空闲的连接(Connection)，否则返回一个新的连接

***async* endPool()**

关闭连接池

***async* query(sql, values)**

* sql \<string>
* values \<array>

代理了连接实例的 query 方法

**table(name)**

* name \<string>

返回一个新的 [查询构造器](QueryBuilder)


### **连接实例(Connection)**

#### 实例方法：

***async* query(sql, values)**

* sql \<string>
* values \<array>

执行查询语句，返回一个包含结果的 [集合](Collection) 或是对象

**table(name)**

* name \<string>

返回一个新的 [查询构造器](QueryBuilder)

**beginTransaction()**

开始事务

***async* commit()**

提交事务并断开连接

***async* rollback()**

回滚事务并断开连接

**end()**

断开连接，如果使用连接池则是释放连接