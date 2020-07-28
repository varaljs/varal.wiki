## Collection 集合

为 对象数组 提供了强大的数据处理函数封装

#### **安装与使用**

```bash
npm install varal-collection --save
```

```javascript
const Collection = require('varal-collection');
let co = new Collection([
    {
        name: 'Bob',
        age: 20,
    },
    {
        name: 'Tom',
        age: 22,
    },
    {
        name: 'Peter',
        age: 25,
    },
]);
console.log(co.where('age', '>=', 22).get());
// [ CollectionObj { name: 'Tom', age: 22 },
//   CollectionObj { name: 'Peter', age: 25 } ]
```

### **实例方法**

> 大部分方法都不会影响原集合，返回集合时指向的是包含新成员对象的新集合对象
> 也不会影响原集合中的成员，就算你在回调中对其进行了修改
> 除了这些函数：pop(); random(); shift(); splice();

#### get([num])

* num \<number>

不传参返回包含所有成员的数组
传参返回包含前 num 个成员的数组
当 num 为 1 时，返回集合第一个 [集合成员](CollectionObj)

#### avg(key)

* key \<string>

返回指定键在集合成员中的平均值

#### chunk(length)

* length \<number>

将集合按指定长度拆分，返回数组

#### clone()

返回二层拷贝的新集合，即集合中的成员均指向新的对象

#### combine(key, value)

* key \<string>
* value \<string>

将数据按照 key 与 value 键名之外的键分组，并将 key 与 value 的键值对关系映射到集合对象中，返回集合

例如，当我们把动态属性用数据表关联实现，并进行联查时，经常会得到以下类型的数据：

```javascript
let data = [
    {
        id: 1,
        username: 'Bob',
        attr_key: 'age',
        attr_value: 22,
    },
    {
        id: 1,
        username: 'Bob',
        attr_key: 'job',
        attr_value: 'Doctor',
    },
    {
        id: 2,
        username: 'Tom',
        attr_key: 'age',
        attr_value: 25,
    },
    {
        id: 2,
        username: 'Tom',
        attr_key: 'job',
        attr_value: 'Teacher',
    },
];
data = new Collection(data);
console.log(data.combine('attr_key', 'attr_value'));
// Collection {
//     data:
//         [ CollectionObj { id: 1, username: 'Bob', age: 22, job: 'Doctor' },
//           CollectionObj { id: 2, username: 'Tom', age: 25, job: 'Teacher' } ] }
```

#### contains(key, value)

* key \<string>
* value \<mixed>

集合中如果包含符合指定键值对的数据返回 true，否则返回 false

#### count()

返回集合成员数量

#### each(callback)

* callback \<function>

遍历集合并为每个成员执行函数，函数返回 false 时停止遍历，返回集合

#### every(callback)

* callback \<function>

遍历集合并为每个成员执行函数，函数返回 false 时停止遍历并返回 false，否则返回 true

#### except(keys)

* keys \<array>

为每个成员移除指定的键

#### filter(callback)

* callback \<function>

返回一个集合, 其包含通过所提供函数实现的测试的所有成员

#### first(callback)

* callback \<function>

返回通过所提供函数实现的测试的第一个成员，否则返回 false

#### groupBy(key)

* key \<string>

将集合成员按照指定键分组，返回包含【键名为集合成员指定键的值；值为所有指定键的值相同的成员的数组】的对象

#### has(key)

* key \<string>

所有成员都包含指定键时返回 true，否则返回 false

#### implode(key, separator)

* key \<string>
* separator \<string>

返回所有成员指定键的值按照分隔符合并的字符串

#### isEmpty()

集合是否为空，返回布尔值

#### last(callback)

* callback \<function>

返回通过所提供函数实现的测试的最后一个成员，否则返回 false

#### max(key)

* key \<string>

返回所有成员中指定键的最大值

#### min(key)

* key \<string>

返回所有成员中指定键的最小值

#### nth(n)

* n \<number>

从第一个开始且包含第一个，每间隔 n 个成员的成员将会被选取，返回包含这些成员的集合

#### only(keys)

* keys \<array>

为每个成员移除指定键以外的键

#### paginate(perPage[, current])

* perPage \<number>
* current \<number>

将成员按每页 perPage 个分组，current 默认为 1，返回包含当前页数据的分页对象

```json
{
    total: 50,
    perPage: 20,
    totalPages: 3,
    currentPage: 1,
    data: [...]
}
```

#### partition(callback)

* callback \<function>

将成员按照所提供函数实现的测试分组，返回包含两组集合的数组 `[CollectionTrue, CollectionFalse]`

#### pluck(key)

* key \<string>

返回包含所有成员指定键的值的数组

#### pop()

删除最后一个成员，并返回该成员，影响原集合

#### prepend(item)

* item \<object>

在集合的开头添加一个新的成员，返回新的集合

#### push(item)

* item \<object>

在集合的末尾添加一个新的成员，返回新的集合

#### random()

随机返回一个成员

#### reduce(callback)

* callback \<function>

对累加器和集合中的每个成员按顺序应用一个函数，将其减少为单个值并返回

#### reject(callback)

* callback \<function>

排除通过所提供函数实现的测试的成员，返回新的集合

#### reverse()

将集合成员的位置颠倒，返回新的集合

#### shift()

删除第一个成员，并返回该成员，影响原集合

#### shuffle()

将集合成员乱序排列，返回新的集合

#### slice(begin, end)

* begin \<numbe>
* end \<number>

返回包含从开始到结束位置（不包括结束）的成员浅拷的新集合

#### some(callback)

* callback \<function>

遍历集合并为每个成员执行函数，函数返回 true 时停止遍历并返回 true，否则返回 false

#### sort(callback)

* callback \<function>

使用指定函数为集合排序，返回新的集合

#### sortBy(key[, method])

* key \<string>
* method \<string>

按照指定键排序，当 method 值为 ‘desc’ 时倒序排序，返回新的集合

#### splice(start[, deleteCount, item1, item2, ...])

* start \<number>
* deleteCount \<number>
* item \<object>

从指定位置 start 开始删除 deleteCount 个成员，deleteCount 为指定时删除 start 后所有成员，若传入 item，则在删除后在 start 位置插入这些新的成员
返回由被删除的成员组成的集合

#### sum(key)

* key \<string>

返回所有成员指定键的值的和

#### take(num)

* num \<number>

获取前 num 个成员，num 为负数时，获取最后 num 个成员，返回新的集合

#### tap(callback)

* callback \<function>

为每个成员应用指定函数，但不会影响这些成员对象，返回原集合

#### toJson([space])

* space \<number>

返回 Json 格式的集合数据，space 用于指定缩进用的空白字符串

#### union(source)

* source \<Collection>

合并两个集合，返回新的集合

#### where(key, op, value)

* key \<string>
* op \<string>
* value \<mixed>

返回包含符合运算条件成员的新集合
op 为运算符，支持 '=', '<>', '>', '>=', '<', '<='

#### whereIn(key, arr)

* key \<string>
* arr \<array>

返回包含符合【指定键的值在 arr 中】成员的新集合

#### whereNotIn(key, arr)

* key \<string>
* arr \<array>

返回包含符合【指定键的值不在 arr 中】成员的新集合

#### [Symbol.iterator]\()

集合实现了此遍历接口，可以直接使用 `foo...of` 语法访问集合成员