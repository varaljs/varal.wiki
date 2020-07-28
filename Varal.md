## Varal 框架类

Varal 类继承于 IoC容器 - Container 类，但一般只用于定义绑定，在实例化 Application 类时将已绑定的内容传递，在 Application 实例中实现这些绑定，详见 [IoC容器与依赖注入](IoC容器与依赖注入.md)

Varal 类通过 `require('varal')` 获取，使用构造方法创建实例。

#### **配置文件**

在实例化服务时，会根据运行环境 `process.env.NODE_ENV` 读取这些文件并覆盖相同的属性：

* config/config.js `总是读取`
* config/config.dev.js 当 `NODE_ENV === 'dev'` 时读取
* config/config.beta.js 当 `NODE_ENV === 'beta'` 时读取
* config/config.prod.js 当 `NODE_ENV === 'production'` 时读取

配置文件格式：

```javascript
module.exports = {
    port: 80, // 默认值为 8888
    debug: true, // 默认值为 false，设为 true 时会在错误页面显示详细信息
    logPath: 'YourLogPath', // 默认值为 'logs'
    viewPath: 'YourViewPath', // 默认值为 'views'
    staticPath: 'YourPublicPath', // 默认值为 'public'
    servicePath: 'YourServicePath', // 默认值为 ‘services’
    controllerPath: 'YourControllerPath' // 默认值为 'controllers'
};
```

> `logPath` 在框架检测到目录不存在时会自动创建，其他的目录均需要手动生成

> **你也可以在其中定义其他值，并使用 `app.config` 来获取它们**

#### **静态属性**

* Controller：用于获取 `Controller` 基类

#### **实例方法**

**run()**

运行服务

**loadFile(filePath)**

* filePath \<string>

读取目标文件，如果其输出一个函数，则将此实例作为参数执行

示例文件 `./route.js`：

```javascript
exports = module.exports = server => {
    server.get('/', app => {
        app.text('Hello World');
    });
};
```

**loadPath(dirPath)**

* dirPath \<string>

读取一个目录的所有文件，功能同 `loadFile()`

**get(path, callback)**

* path \<string>
* callback \<function | string>

创建一个接收 `GET` 请求的路由，当 callback 为函数时，请求将会由该函数处理，当 callback 为字符串时，将会交给控制器(Controller)处理

**post(path, callback)**

* path \<string>
* callback \<function | string>

创建一个接收 `POST` 请求的路由

**any(path, callback)**

* path \<string>
* callback \<function | string>

创建一个接收任意方法请求的路由

**route(method, path, callback)**

* method \<string>
* path \<string>
* callback \<function | string>

创建一个接收请求方法为 method 的路由

**group([options, ]callback)**

* options \<object>
* callback \<function>

创建一个路由组，options 为可选参数，用于传入配置对象，callback 回调用于定义组内的路由

**add(name, callback[, priority])**

* name \<string>
* callback \<function>
* priority \<number>

定义一个中间件，name 为中间件命名，callback 回调用于处理请求，priority 为优先级，默认值为 100

**use(middleware)**

* middleware \<Array | string>

加载全局中间件，middleware 为中间件命名

**on(eventName, listener)**

* eventName \<any>
* listener \<function>

代理了实例属性 emitter（`EventEmitter` 实例） 的 on 方法

**log(type, content)**

* type \<string>
* content \<string>

记录内容至日志文件中，格式为 `[yyyy-mm-dd HH:MM:ss][type][content]`