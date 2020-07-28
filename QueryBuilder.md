## QueryBuilder 查询构造器

查询构造器由 `varal-rds` 实例的 table 方法创建

#### 实例方法：

***async* get([num])**

* num \<number>

执行 `SELECT` 查询，并返回包含结果的 [集合](Collection)
num 指定获取集合前n条数据，当 num 为 1 时，将返回第一条数据的 [集合成员对象](CollectionObj)

***async* first()**

返回 `this.get(1)`

***async* insert(values)**

* values \<object>

执行 `INSERT` 查询，values 为插入数据的键值对对象
当使用 MySQL 时返回一个对象，其属性 `insertId` 为插入数据的主键值
当使用 PostgreSQL 时返回新插入数据的 [集合成员对象](CollectionObj)

***async* update(values)**

* values \<object>

执行 `UPDATE` 查询，values 为更新数据的键值对对象

***async* delete()**

执行 `DELETE` 查询

**select(...fields)**

* field \<string | array>

指定返回的字段，并返回当前实例
当 field 为数组时，第一个成员为字段名，第二个成员为别名

```javascript
await mysql.table('user').select(['username', 'name'], ['password', 'pwd']).get()
// SELECT username as name,password as pwd FROM user;
```

**where(key[, op, value1, value2])**

* key \<string>
* op \<string>
* value1 \<mixed>
* value2 \<mixed>

指定查询条件，并返回当前实例
op 为运算符，支持 '=', '<>', '>', '>=', '<', '<=', 'like', 'in', 'between'

当 op 为 ‘=’ 时，可以省略：

```javascript
await mysql.table('user').where('id', 1).get();
```

当 op 为 'in' 时，value1 应为一个数组：

```javascript
await mysql.table('user').where('id', 'in', [1, 2, 3]).get();
```

当 op 为 'between' 时，应传入 value2 参数：

```javascript
await mysql.table('user').where('id', 'between', 1, 100).get();
```

也可以只传入一个数组同时定义多组查询条件：

```javascript
await mysql.table('user').where([
	['id', 'between', 1, 100],
    ['age', '>=', 20]
]).get();
```