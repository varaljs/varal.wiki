## Service 服务

框架提供了开箱即用的服务层设计，你应当将具体的数据处理逻辑（如数据库操作）写在服务上，而控制器只负责业务逻辑

#### **服务文件**

服务文件需放在与配置对应的目录中

`services/UserService.js`：

```javascript
class UserService {

    getUserInfo(id) {
        // 查询数据库
    }

}

exports = module.exports = UserService;
```

通过请求实例来调用它：

```javascript
app.service('UserService').getUserInfo(1);
```

服务文件通过 [IoC容器](IoC) 实例化，但默认没有任何依赖，如果你希望在服务类中调用 Application 实例，参考 [类的依赖注入](DI)

