## **IoC容器与依赖注入**

关于 IoC（控制反转） 和 DI（依赖注入）有很多文章，在此不作概念上的详细介绍

#### **为什么要使用**

本框架的控制器 `Controller` 基类使用了依赖注入，但仅仅将 `Application` 实例注入并不能看出来解决了什么痛点问题，所以我们来将场景复杂化：

我们有一个 `ORM Model` - `User` 类，先忽视它的依赖
还有一个服务类 `UserService`，它依赖于 `User` 类
现在我们需要在 `UserController` 中使用 `UserService`：

```javascript
const User = require(./User);
const UserService = require(./UserService);
const UserController = require(./UserController);
const user = new User();
const userService = new UserService(user);
const userController = new UserController(userService);
```

传统的方式需要你在实例化复杂类的时候，手动创建它的依赖，并且**当某个类的构造方法变动时，需要同时修改所有实例化它的代码**，如果项目复杂，是件非常可怕的事情

而使用 `IoC容器` 去实例化类时，仅仅需要一行代码，因为依赖关系已经在类中定义好了，容器将会去处理：

```javascript
const UserController = require(./UserController);
const userController = container.make(UserController);
```

**这对于模块的解耦与扩展是非常友好的**
<br/>

#### **IoC容器**

本框架的底层容器为 `Varal` 类与 `Application` 类，在 `Application` 实例化时，会将在 `server` 实例中绑定的实现传递给 `app` 实例。大多数情况下：在 `server` 实例中使用 `bind()` 定义绑定关系，在 `app` 实例中使用 `make()` 实现

**实例属性**：
* binds：数组，绑定的实现
* instances：数组，绑定的实例

**实例方法**：
* **bind(abstract, concrete)：**
	
    第一个参数为字符串，作为绑定的命名，第二个参数可以为任何类型
    
    当第二个参数是一个回调函数时，将会把当前的容器实例作为此回调的第一个参数，将 `make()` 方法的第二个以及之后的参数依次传递，此回调函数在获取绑定时将立即执行
    
    绑定一个实现：
    
    ```javascript
    server.bind('foo', () => {
    	return new Foo();
    });
    ```
    
    可以在回调中使用 `make()` 方法，也能传递参数：
    ```javascript
    server.bind('foo', (ctn, ...args) => {
    	const bar = ctn.make('bar');
    	return new Foo(bar, ...args);
    });
	```
    
	绑定一个单例：
    
    ```javascript
    const foo = new Foo();
    server.bind('foo', foo);
    ```
    
    绑定后在该容器生命周期内任何时候任何地方调用 `make('foo')` 都将返回同一个实例
    
    **重复绑定同一命名将会覆盖之前的值**
    <br/>
    
* **make(abstract, ...args)：**

	获取一个绑定，第一个参数为绑定命名或是一个类，其后的参数将传递至 `实现回调` 或是类的构造方法上
    
    ```javascript
    const foo = app.make('foo', 1, 2, 3);
    const userController = app.make(UserController);
    ```
    
    当传入一个类时，容器将会判断此类是否按照规范定义了依赖，如果是则去实现它，否则没有返回值，见 [类的依赖注入](DI)