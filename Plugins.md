## Plugins 插件

通过设置配置文件的 `plugins` 属性即可在框架中轻松地集成其他服务

```javascript
// config/config.js
const somePackage = require('somePackage');

module.exports = {
    plugins: [
        {
            // 注册至容器中的名字
            name: 'app.somePackage',
            // 使用单例模式
            singleton: true,
            // 实现方法
            concrete: ctn => {
            	return new somePackage();
            }
        }
    ]
};
```

框架启动时会**按照顺序**将 `plugins` 数组内的配置注册进 [服务容器](IoC) 中

当 `singleton` 为 `false`，在调用插件时才会执行实现方法
当 `singleton` 为 `true`，在加载插件时就会执行实现方法，并在每次调用时返回相同的实例

> 所以当某些插件注册为单例模式且使用容器的依赖注入来管理依赖关系时，配置的顺序十分重要
