# ChatRoom V3

**Python分布式交互框架！快速建立可靠的网络连接！**

![main][1]

## 安装

    pip install -U ChatRoom-jianjun

## 简介

通过搭建 `ChatRoom` 集群, 让集群内用户 `User` 互相进行交互, 并通过 `Room` 监控 `User` 运行状况.

![main][2]

`Room` 调度所有 `User` 的连接, 同一局域网如 `Net A` 和 `Net B` 内 `User` 只能局域网内互联, `User H` 是具有公网IP的用户节点, 所有的 `User` 都会与 `User H` 建立连接.

  [1]: https://raw.githubusercontent.com/EVA-JianJun/GitPigBed/master/blog_files/img/room_app_main.png
  [2]: https://raw.githubusercontent.com/EVA-JianJun/GitPigBed/master/blog_files/img/ChatRoom_architecture.png