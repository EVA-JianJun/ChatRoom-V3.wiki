# ChatRoom V3

**Python分布式交互框架！快速建立可靠的分布式网络集群！**

<div align=center>
    <img src="https://raw.githubusercontent.com/EVA-JianJun/ChatRoom-V3/master/images/main.png" width="100%" height="100%" >
</div>
<p align="center"><font size=2>Room Gui</font></p>
<div align=center>
    <img src="https://raw.githubusercontent.com/EVA-JianJun/ChatRoom-V3/master/images/config.png" >
</div>
<p align="center"><font size=2>邮件配置</font></p>
<div align=center>
    <img src="https://raw.githubusercontent.com/EVA-JianJun/ChatRoom-V3/master/images/setting.png" >
</div>
<p align="center"><font size=2>设置</font></p>
<div align=center>
    <img src="https://raw.githubusercontent.com/EVA-JianJun/ChatRoom-V3/master/images/log1.png" >
    <img src="https://raw.githubusercontent.com/EVA-JianJun/ChatRoom-V3/master/images/log2.png" >
</div>
<p align="center"><font size=2>错误通知</font></p>

## 安装

    pip install -U ChatRoom-jianjun

## 简介

一个 `ChatRoom` 由一个 `Room` 和多个 `User` 组成, `Room` 控制 `User` 之间的连接.
 `Room` 监控管理 `User` 运行状况, `User` 连接后可以互相进行通讯:

* **发送数据**: send
* **请求数据**: get
* **发送文件**: send_file
* **接收文件**: recv_file
* **发送目录**: send_path
* **分享变量**: share
* **共享状态**: status

**`User` 交互通讯支持所有的Python内置变量类型和绝大多数的第三方变量类型!**

<div align=center>
    <img src="https://raw.githubusercontent.com/EVA-JianJun/GitPigBed/master/blog_files/img/ChatRoom_architecture.png" width="100%" height="100%" >
</div>
<p align="center"><font size=2>ChatRoom架构图</font></p>