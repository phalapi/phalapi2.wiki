# 如何请求接口服务

## HTTP协议下的请求方式

对于PhalApi，默认是通过HTTP协议进行通信的。根据接口服务的具体实现，可以使用GET或POST方式请求。  

## 如何指定待请求的接口服务？

默认情况下，可以通过service参数指定待请求的接口服务，当service未传时，缺省使用默认接口服务，即：App.Site.Index。以下三种方式是等效的，都是请求默认接口服务。  

 + 未传service参数
 + ?service=Site.Index，省略命名空间，默认使用App
 + ?service=App.Site.Index，带有命名空间前缀  

 也就是说，当请求除默认接口服务以外的接口服务时，其格式可以二选一：  

 + ?service=Class.Action
 + 或者：?service=Namespace.Class.Action

其中，Namespace表示命名空间前缀，Class为接口服务类名，Action为接口服务方法名，这三者通常首字母大写，并使用英文点号分割。最终执行的类方法是：Namespace/Api/Class::Action()。需要注意的是：  

### 关于Namespace命名空间

Namespace是指命名空间中```/Api/```的前半部分。并且需要在根目录下的composer.json文件中进行autoload的注册，以便能正常自动加载类文件。如注册App命名空间：  
```
{
    "autoload": {
        "psr-4": {
            "App\\": "src/app"
        }
    }
}
```
当命名空间存在子命名空间时，在请求时使用下划线分割。反过来，当不存在多级命名空间时，命名空间不应该含有下划线。 

### 关于Class接口服务类名

Class接口服务类名是指命名空间中```/Api/```的后半部分，并且必须是[PhalApi/Api](https://github.com/phalapi/kernal/blob/master/src/Api.php)的子类。当命名空间存在子命名空间时，在请求时同样改用下划线分割。类似的，当不存在多级命名空间时，命名空间不应该含有下划线。  

### 关于Action接口服务方法名

待请求的Action，应该是public访问级别的类方法，并且不能是[PhalApi/Api](https://github.com/phalapi/kernal/blob/master/src/Api.php)已经存在的方法。

### 一些示例

以下是一些综合的示例。  

PhalApi 2.x 请求的service参数|对应的文件|执行的类方法
---|---|---
无|./src/app/Api/Site.php|Site::Index()
?service=Site.Index|./src/app/Api/Site.php|Site::index()
?service=Weibo.Login|./src/Api/Weibo.php|Weibo::login()
?service=User.Weibo.Login|./src/user/Api/Weibo.php|Weibo::login()
?service=App_User.Third_Weibo.Login|./src/app/user/Api/Third/Weibo.php|Weibo::login()

上面示例中假设，已经在composer.json中配置有：  
```
{
    "autoload": {
        "psr-4": {
            "App\\": "src/app",
            "User\\": "src/user",
            "App\\User\\": "src/app/user"
        }
    }
}
```

## 扩展：如何定制接口服务的传递方式？

虽然我们约定统一使用```?service=Namespace.Class.Action```的格式来传递接口服务名称，但如果项目有需要，也可以采用其他方式来传递。例如类似于Yii框架的请求格式：```?r=Namespace/Class/Action```。  

如果需要定制传递接口服务名称的方式，可以重写[PhalApi\Request::getService()](https://github.com/phalapi/kernal/blob/master/src/Request.php)方法。以下是针对改用斜杠分割，并换用r参数名字的实现代码片段。  
```php
// 文件 ./src/app/Common/Request.php

<?php
namespace App\Common;

class Request extends \PhalApi\Request {

    public function getService() {
        // 优先返回自定义格式的接口服务名称
        $service = $this->get('r');
        if (!empty($service)) {
            $namespace = count(explode('/', $service)) == 2 ? 'App.' : '';
            return $namespace . str_replace('/', '.', $service);
        }

        return parent::getService();
    }
}
```

实现好自定义的请求类后，需要在项目的DI配置文件[./config/di.php](https://github.com/phalapi/phalapi2/blob/master/config/di.php)进行注册。在最后的加上一行：  
```php
$di->request = new App\Common\Request();
```

这时，便可以通过新的方式来进行接口服务的请求的了。即：  

原来的方式|现在的方式
---|---
?service=Site.Index|?r=Site/Index   
?service=App.Site.Index|?r=App/Site/Index   
?service=Hello.World|?r=Hello/World  
?service=App.Hello.World|?r=App/Hello/World 


这里有几个注意事项： 

 + 1、重写后的方法需要转换为原始的接口服务格式，即：Namespace.Class.Action，注意别遗漏命名空间。   
 + 2、为保持兼容性，子类需兼容父类的实现。即在取不到自定义的接口服务名称参数时，应该返回原来的接口服务。  

是不是觉得很好玩？可以立马亲自尝试一下哦。定制你最喜欢的请求方式。