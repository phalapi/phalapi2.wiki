# 下载与安装

PhalApi 2.x 与PhalApi 1.x 系列一样，要求PHP >= 5.3.3。

## 快速安装

PhalApi 2.x 版本的安装很简单，首先下载[phalapi2](https://github.com/phalapi/phalapi2)项目源代码。可以下载Zip压缩包，也可以使用Git命令检出。如：  
```bash
$ git clone https://github.com/phalapi/phalapi2.git
```

然后，进入PhalApi2项目目录后，进行composer安装，即： 
```bash
$ composer install
```

> 温馨提示：为提高友好度，phalapi2中已带有缺省vendor安装包，从而减轻未曾接触过composer开发同学的学习成本。即便composer安装失败，也可正常运行PhalApi 2.x。  

### Nginx配置

如果使用的是Nginx，可参考以下配置。  
```
server {
    listen 80;
    server_name dev.phalapi.net;
    root /path/to/phalapi2/public;
    charset utf-8;

    location / {
        index index.php;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    access_log logs/dev.phalapi.net.access.log;
    error_log logs/dev.phalapi.net.error.log;
}
```


重启Nginx并配置本地HOSTS后，可通过以下链接，访问默认接口服务。  
```
http://dev.phalapi.net
```

> 温馨提示：推荐将访问根路径指向/path/to/phalapi2/public。后续开发文档中，如无特殊说明，均约定采用此配置方式。

### Apache配置

如果使用的是Apache，可参考以下配置。  
```
// TODO
```

### XAMPP配置

如果使用的是XAMPP集成环境，只需要将项目源代码phalapi整个目录复制到xampp的htdocs目录下即可。打开XAMPP控制面板并启动Apache后，便可通过以下链接，访问默认接口服务。  
```
http://localhsot/phalapi2/public/
```


以上不管何种配置，正常情况下，访问默认接口服务可以看到类似这样的输出：  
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