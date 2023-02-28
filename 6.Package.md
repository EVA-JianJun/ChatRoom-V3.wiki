# Package 包功能

ChatRoom 包不是指 Python 的 site-packages 程序包，而是专门为 ChatRoom 设计的包.

包(Package )就是包含服务端代码和客户端代码等具体需求的一个整体, 每个 User 都可以开发自己的包, 其他用户可以下载安装使用这个包.

开发的 User 作为服务端, 其他使用该包的 User 作为客户端, 包的功能和函数接口由开发者 User 统一维护管理, 包可以自动维护更新.

# demo 默认包
每个 User 对象创建成功后, 会在 `.User` 文件夹下自动生成 `Package` 文件夹, 这个文件夹为包目录, 该目录二级目录为各用户名称目录, 比如以 `Foo` 用户为例:

```
.User
    Package
        Foo
            demo
                data/
                Lib/
                __init__.py
                client.py
                config.py
                log.py
                redeme.md
                server.py
            demo2
                ...
        Bar
            abc
                __init__.py
                config.py
                log.py
                client.py
                redeme.md
```

自动生成的包文件为 `demo` 和 `demo2`, 默认这两个包是不启用的, 因为该 User 的名称为 Foo, 所有 Foo 文件夹下的所有包都属于 Foo 用户, 这里面的包既包含了服务端源代码 `server.py` 也包含了客户端代码 `client.py`.

如果 Foo 安装了其他用户如 Bar 用户开发的包 `abc`, 那么在该目录下会出现 `Bar` 用户文件夹, 该文件夹下有 abc 包文件夹. 由于 abc 为客户端包, 所以该包没有 `server.py` 文件, 只有 `client.py` 文件.

# 各文件说明

## config.py

    # -*- coding: utf-8 -*-
    # AucoCython No Compile
    class Config():
        """ 包配置 """
        # 启用
        ENABLE = False
        # 自动更新
        AUTO_UPDATE = True
        # 热更新
        THERMAL_RENEWAL = False
        # 包名称
        NAME = "demo"
        # 简介
        INTRODUCTION = "demo introduction"
        # 版本
        VERSION = "v1.0.0"
        # 作者
        AUTHOR = "Demo User"
        # 作者邮箱
        AUTHOR_EMAIL = "xxx@gmail.com"
        # 包官网
        URL = "https://xxx.xxx.com"
        # 依赖包
        REQUIRES = [
            "pandas>=1.5.0",
            "requests==2.28.1",
        ]
        # 平台
        PLATFORM = "Windows"
        # Python版本
        PYTHON_VERSION = ">=3.8.0"
        # 安全文件夹列表
        SAFE_PATH_LIST = [
            "$PAC/data",
            "package_test_path",
        ]


### ENABLE
**是否启用包**

默认的 `demo` 和 `demo2` 不启用, 把这个变量设置为 True 重启 User 后就可以启用这两个包

### AUTO_UPDATE
**是否自动更新**

如果启用, 服务端包更新后, 客户端会自动接收更新推送并更新

### THERMAL_RENEWAL
**是否支持热更新**
这个功能由开发者设定

* 热更新: 需要重启才能更新
* 冷更新: 不需要重启就可以更新

更新主要是更新包文件, 接口函数功能, 增加减少接口函数, 因为有些包包打开并占用包中资源文件, 比如实例 `demo` 包会导入一个 `pyd` 文件, 所以该包不支持热更新.

### NAME
**包名称**
需要和外部的文件夹名称一致

### INTRODUCTION
**简介**
一句话, 随便写

### VERSION
**版本**
包版本, 包的更新需要修改这个参数, 服务端重启后载入高版本包才能正确推送给客户端进行更新

### AUTHOR
**包作者**

### AUTHOR_EMAIL
**作者邮箱**

### URL
**包官网, 包网址**

### REQUIRES
**依赖包**
不会自动进行安装, 需要客户端机器手动按需进行安装

### PLATFORM
**平台**
操作系统说明, 只做标注, 不进行检测

## PYTHON_VERSION
**Python 版本**
只做标注, 不进行检测

## SAFE_PATH_LIST
**安全文件夹**
参考 User 安全文件夹, 会添加这里设定的安全文件夹
其中 "$PAC" 表示本包目录, 这里 "$PAC/data" 表示包里的 "data" 文件夹