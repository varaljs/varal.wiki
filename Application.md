## Application 请求生命周期

Application 类继承于 IoC容器 - Container 类，详见 [IoC容器与依赖注入](IoC)

每当请求发生时，都会实例化一个 Application 对象，它提供的属性和方法可以对该请求进行处理，它经常作为参数出现在本框架的回调中，如路由与中间件

#### **实例属性**

* config: 配置对象
* req：request 对象
* res：response 对象
* resStatus：响应状态码，默认为 200
* resStatusMessage：响应状态信息，默认会根据状态码返回对应的状态信息
* resHeaders：包含响应头部信息的对象
* resBody：包含响应内容的数组
* resEndWith：响应处理方式，可能值为 `null`，`route`，`static`
* path：请求路径
* cookies：请求中 cookie 键值对的对象
* fields：请求中的参数，包括 Url 参数、`application/x-www-form-urlencoded` 表单参数以及 `form-data` 单表参数
* files：请求中上传的文件数组，数组中的对象属性如下：
    + fieldName: 字段名
    + originalFilename: 原文件名
    + path: 临时文件路径
    + headers: 头部信息对象
    + size: 文件大小
* data：空对象，用于开发者传递数据

#### **实例方法**

**setStatus(status)**

* status \<number>

设置响应状态码，默认为 `200`

**setStatusMessage(msg)**

* msg \<string>

设置响应状态信息，默认会根据状态码返回对应的状态信息

**setHeaders(headers)**

* headers \<headers>

设置一组 header，参数类型为对象，将会与当前的 headers 对象合并，并覆盖同名 header

**setHeader(name, value)**

* name \<string>
* value \<string>

设置一项 header，并覆盖同名 header

**removeHeader(name)**

* name \<string>

删除一项 header

**clearHeaders()**

清除所有已设置的 header

**initRes()**

重置响应内容

**write(data)**

* data \<string>

添加内容至响应主体，但只会暂存数据，并不会立即发送

**text(string)**

* string \<string>

设置 header：`Content-Type: text/plain`，将 string 作为参数调用 write 方法

**json(object)**

* object \<object>

设置 header：`Content-Type: application/json`，把 object 转换为 json 字符串，并将其作为参数调用 write 方法

**html(data)**

* data \<string>

设置 header：`Content-Type: text/html`，将 string 作为参数调用 write 方法

**render(view, object)**

* view \<string>
* object \<object>

使用视图目录下的 view 文件（参数省略后缀）作为模板，传递 object 进行渲染，并将结果作为参数调用 html 方法

框架使用 [art-template](https://github.com/aui/art-template) 作为模板引擎

**route(name)**

* name \<string>

跳转至命名为 `name` 的路由处理

**redirect(url)**

* url \<string>

设置状态码为 302 并重定向至指定 url

**resEnd(msg)**

* msg \<string>

发送响应头部与内容，并调用 `request.end(msg)`，此方法之后设置的响应内容将不会生效

> 在所有中间件与路由处理完后会自动调用此方法

**resIsEnd()**

响应是否已经结束，返回布尔值

**error(err)**

* err \<Error>

抛出错误，重置响应，设置状态码 500 并输出错误页面，当调试模式开启时页面会显示详细错误信息

**emit(eventName, ...args)**

代理了 `Varal` 实例属性 emitter（`EventEmitter` 实例） 的 emit 方法

**log(type, content)**

代理了 `Varal` 实例的 log 方法

**setCookie(name, value[, options])**

* name \<string>
* value \<string>
* options \<object>

设置响应 cookie，基于 [cookie](https://www.npmjs.com/package/cookie)，参考该模块的 cookie.serialize 方法

额外增加了 options.key 属性，用于防止客户端篡改 cookie 值

**getCookie(name[, key])**

* name \<string>
* key \<string>

获取请求 cookie，当使用了 key 加密且值发生了变化时会返回 false

**service(name)**

* name \<string>

获取服务目录下文件名为 `name.js` 的类的实例