## Middleware 中间件

使用 Varal 实例的 `add()` 方法来定义中间件：

```javascript
server.add('auth', (app, next) => {
    const username = app.fields.username;
    const password = app.fields.password;
    // Do auth
    next();
});
```

**add(name, callback[, priority])**

* name \<string>
* callback \<function>
* priority \<number>

回调中的 `next` 参数用于将请求传递给下一个中间件或路由，**它在回调中的位置会影响中间件的执行顺序**
priority 为优先级，默认值为 100

**异步中间件：**

在回调前增加 `async` 关键字即可定义异步中间件

```javascript
server.add('async', async (app, next) => {
	console.log('async start');
    next();
    await new Promise(resolve => {
        setTimeout(() => {
            resolve();
        }, 3000);
    });
    console.log('async done');
});
```

你也可以将 `next()` 放在异步操作后执行，这将使请求在异步操作完成后才能继续向下执行

```javascript
server.add('sleep', async (app, next) => {
	console.log('sleep start');
    await new Promise(resolve => {
        setTimeout(() => {
            resolve();
        }, 3000);
    });
    next();
    console.log('sleep end');
});
```

#### **加载全局中间件**

使用 Varal 实例的 `use()` 方法来加载全局中间件，参数可以为字符串或是数组：

```javascript
server.use(['auth', 'api']);
```

#### **为路由附加中间件**

在路由方法后链式调用 `use()` 方法来加载路由级中间件，参数可以为字符串或是数组：

```javascript
server.get('/', app => {
    // Do something
}).use(['auth']);
```

#### **为路由组附加中间件**

在 `group()` 方法的第一个参数中定义，值只能为数组

```javascript
server.group({middleware: ['auth']}, group => {
    // Some route
});
```

#### **中间件的顺序**

中间件的加载顺序遵循以下规则：

* 按照 全局 -> 路由组 -> 路由 级别的顺序加载
* 同一级别下的中间件先加载优先级数值低的，再按定义先后顺序加载