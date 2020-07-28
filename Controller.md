## Controller 控制器

在路由方法中不使用回调，而是传入一个符合约定格式的字符串，来调用控制器中的方法：

```javascript
server.get('/', 'HomeController@index');
```

#### **控制器文件**

控制器文件需放在与配置对应的目录中，并继承于框架提供的 Controller 基类

`controllers/HomeController.js`：

```javascript
const Controller = require('varal').Controller;

class HomeController extends Controller {

    index() {
        this.app.render('test', {
            'title': 'Hi!',
            'body': 'This a response via HomeController'
        });
    }

}

exports = module.exports = HomeController;
```

控制器在被调用时不同于传统使用回调传参的方式去构建，而是通过 [IoC容器](IoC) 自动注入 Application 实例