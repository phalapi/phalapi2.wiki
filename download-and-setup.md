# 下载与安装

PhalApi 2.x 与PhalApi 1.x 系列一样，要求PHP >= 5.3.3。

## 快速安装

PhalApi 2.x 版本的安装很简单，首先下载[PhalApi2](https://github.com/phalapi/PhalApi2)项目源代码。可以下载Zip压缩包，也可以使用Git命令检出。如：  
```bash
$ git clone https://github.com/phalapi/PhalApi2.git
```

然后，进入PhalApi2项目目录后，进行composer安装，即： 
```bash
$ composer install
```

> 温馨提示：为提高友好度，PhalApi2中已带有缺省vendor安装包，从而减轻未曾接触过composer开发同学的学习成本。即便composer安装失败，也可正常运行PhalApi2。  

最后，可通过以下链接，访问默认接口服务。  
```
http://localhsot/path/to/phalapi2/public/
```

正常情况下，可以看到类似这样的输出：  
```
{
    "ret": 200,
    "data": {
        "title": "Hello World!",
        "content": "PHPer您好，欢迎使用PhalApi！",
        "version": "2.0.1",
        "time": 1499477583
    },
    "msg": ""
}
```

> 温馨提示：推荐将访问根路径指向/path/to/phalapi2/public。

至此，安装完毕！


## 如何升级PhalApi 2.x框架？

在composer的管理下，升级PhalApi 2.x 版本系列非常简单。只需要修改composer.json文件，指定相应的版本即可。

例如，当前使用的是PhalApi 2.0.1，如下所示：
```
{
    "require": {
        "phalapi/kernal": "2.0.1"
    }
}
```

当需要升级到PhalApi 2.0.2，则可以改成： 
```
{
    "require": {
        "phalapi/kernal": "2.0.2"
    }
}
```

随后执行composer更新操作即可。对应命令操作为：  
```bash
$ composer update
```

> 温馨提示：关于composer版本的说明，可参考[Composer中文文档 - 包版本](http://docs.phpcomposer.com/01-basic-usage.html#Package-Versions)。