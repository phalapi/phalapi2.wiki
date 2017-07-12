# 运行Hello World

此文章假设你已成功安装PhalApi2项目，如果尚未安装，可阅读[下载与安装](download-and-setup)。  

## 编写一个接口

在PhalApi 2.x 版本中，项目源代码放置在/path/to/PhalApi2/src目录中。里面各个命名空间对应一个子目录，默认命名空间是app，里面主要有Api、Domain、Model这三个目录以及存放函数的functions.php文件。例如像是这样的目录结构：  
```bash
./src/
└── app
    ├── Api
    ├── Domain
    ├── functions.php
    └── Model
```

当需要新增一个接口时，先要在Api层添加一个新的接口文件。例如对于Hello World示例，可以使用你喜欢的编辑器创建一个./src/app/Api/Hello.php文件，并在里面放置以下代码。  
```php
// 文件 ./src/app/Api/Hello.php
<?php
namespace App\Api;

use PhalApi\Api;

class Hello extends Api {

    public function world() {
        return array('title' => 'Hello World!');
    }
}
```

编写接口时，需要特别注意：  

 + 1、默认所在命名空间必须为```App\Api```。
 + 2、具体实现的接口类必须是```PhalApi\Api```的子类。

 ## 访问一个接口

 通常情况下，建议可访问的根路径设为/path/to/PhalApi2/public。若未设置，此时接口访问的URL格式为：```接口域名/public/?service=Namespace.Class.Action```。其中，service参数用于指定待请求的接口服务，由三部分组成。分别是：    

组成部分|是否必须|默认值|说明
---|---|---|---
Namespace|可选|App|Api命名空间前缀，多级命名空间时用下划线分割
Class|必须|无|待请求的接口类名，通常首字母大写
Action|必须|无|待请求的接口类方法名，通常首字母大写。若Class和Action均未指定时，默认为Site.Index

例如，上面新增的Hello World接口的访问链接为：  
```
http://localhsot/phalapi2/public/?service=Hello.World
```

或者可以使用完整的写法，带上命名空间App：  
```
http://localhsot/phalapi2/public/?service=App.Hello.World
```

若已经配置域名，并将根路径设为/path/to/PhalApi2/public，则可以更精简的URL，例如：  
```
http://dev.phalapi.net/?service=Hello.World
```

## 接口返回

默认情况下，接口的结果以JSON格式返回，并且返回的顶级字段有状态码ret、业务数据data，和错误提示信息msg。其中data字段对应接口类方法返回的结果。如Hello Wolrd示例中，返回的结果是：  
```
{"ret":200,"data":{"title":"Hello World!"},"msg":""}
```

JSON可视化后是：  
```
{
    "ret": 200,
    "data": {
        "title": "Hello World!"
    },
    "msg": ""
}
```


恭喜！你已精通PhalApi 2.x 接口开发了！