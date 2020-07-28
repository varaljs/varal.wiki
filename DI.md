## **类的依赖注入**

我们以此框架的 `Controller` 基类举例：

```javascript
class Controller {

    static injector(ctn) {
        return [
            ctn.make('app')
        ]
    }

    constructor(app) {
        this.app = app;
    }

}

exports = module.exports = Controller;
```

静态方法 `injector` 用于定义依赖，它返回一个数组，容器将按照顺序将数组内容传入至此类的构造方法中。
数组成员可以是任何类型，但推荐使用容器提供的 `make()` 方法（如上述的 `Application` 实例），当 `make()` 方法检测到将要实例化的类也定义了依赖时，将会递归这一过程

框架 `0.6.8` 开始支持预定义属性名的依赖注入：

```javascript
static injector(ctn) {
    return new Map([
    	['app', ctn.make('app')]
    ])
}
```

使 `injector` 方法返回一个 `Map` 实例而不是数组，容器会将其中的 value 注入到实例的 [key] 属性中，而不用在构造方法中定义，这让子类继承后自定义构造方法便捷很多