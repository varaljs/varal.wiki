## Route 路由

可以使用 Varal 实例的 `get()` 、 `post()` 与 `route()` 方法来定义路由：

```javascript
const varal = require('varal');
const server = new varal();
server.get('/', app => {
    app.text('Hello World');
});
server.post('/', app => {
    app.text('This is POST');
});
server.route('DELETE', '/', app => {
	// Do Something
})
```

当然，加上 `async` 关键词也可定义使用异步回调函数的路由

#### **路由的命名与跳转**

在上述三种路由方法后可以链式调用 `name()` 方法来给路由命名：

```javascript
server.get('/', app =>  {
    app.text('Hello World');
}).name('index');
```

使用 Application 实例的 `route()` 方法来跳转至其他路由器：

```javascript
server.get('/index', app =>  {
    app.route('index');
});
```

#### **解析路径中的参数**

在路由路径中使用大括号来接收参数，参数会按照顺序传递至回调方法中：

```javascript
server.get('/user/{id}/info', (app, id) => {
    app.text('User\'s ID is ' + id);
});
```

#### **解析表单中的参数**

请求中的 URL 参数与表单数据都会存放在 Application 实例的 `fields` 属性中：

```javascript
server.post('/login', app => {
    const username = app.fields.username;
    const password = app.fields.password;
    // Do auth
});
```

#### **路由组**

使用 Varal 实例的 `group()` 方法创建一个路由组

```javascript
server.group({middleware: 'web'}, group => {
    group.group({prefix: 'products'}, group => {
        group.get(/***/);
    });
    group.group({prefix: 'user', middleware: ['auth']}, group => {
        group.get(/***/);
    });
});
```

该方法接收一至两个参数，第一个参数为可选的配置对象：

* prefix：路由前缀
* middleware：中间件数组
* priority：优先级，默认100，值低的优先匹配

第二个参数为一个回调函数，传入一个 `Group` 类的实例，同样拥有上述的与路由相关的方法（实际上 `Varal` 实例的路由方法是指向了默认路由组的路由方法）

#### **独立的路由文件**

框架默认会加载 `routes` 目录下的所有文件并将符合规范的作为路由处理，路由文件格式如下：

```javascript
exports = module.exports = server => {
    server.get('/', app => {
        app.text('Hello World');
    });
};
```