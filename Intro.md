## Varal - 0.7.4 文档

Varal 是一个运行于 `Node`，使用 `ES6` 编写的，拥有诸多面向对象特性的 Web 服务框架

#### **环境要求**

* Node >= 7.6.0

#### **安装**

```bash
npm install varal --save
```

#### **基础**

* [服务与配置](Varal.md)
* [请求生命周期](Application.md)
* [路由](Route.md)
* [中间件](Middleware.md)
* [控制器](Controller.md)
* [服务](Service.md)
* [插件](Plugins.md)

#### **综合**

* [数据库](Database.md)
* [集合](Collection.md)
* [服务容器](IoC.md)

#### **目录结构**

Varal 目前并没有提供项目结构生成器，所以在默认配置下，你需要在程序运行目录（即命令行当前所在目录）手动生成这些文件夹：

* config - 配置文件目录
* controllers - 控制器文件目录
* public - 静态文件目录
* services - 服务文件目录
* views - 视图模板文件目录

你也可以在实例化服务时通过传入配置对象或者修改属性来更改这些路径

#### **Hello World**

```javascript
const varal = require('varal');
const server = new varal();
server.get('/', app => {
    app.text('Hello World');
});
server.run();
```
访问 `localhost:8888` 查看运行结果