## CollectionObj 集合成员

`varal-collection` 为集合成员也提供了一些有用的方法

#### toMap()

转换成 Map 类型并返回

#### toJson()

转换成 Json 字符串并返回

#### diff(target)

* target \<object>

返回包含【此对象的键值对中与目标对象不全等于的键值对】的 CollectionObj 实例

#### except(keys)

* keys \<array>

除去指定键，返回新的 CollectionObj 实例

#### forget(key)

* key \<string>

删除指定键，返回此实例

#### keys()

返回包含此对象所有键的数组

#### same(target)

* target \<object>

返回包含【此对象的键值对中与目标对象全等于的键值对】的 CollectionObj 实例

#### only(keys)

* keys \<array>

只保留指定键，返回新的 CollectionObj 实例

#### values()

返回包含此对象所有值的数组

#### [Symbol.iterator]\()

集合成员实现了此遍历接口，可以直接使用 `foo...of` 语法访问成员属性