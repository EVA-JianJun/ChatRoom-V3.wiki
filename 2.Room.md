# Room Gui

安装完毕直接命令行输入 `room` 打开 Room Gui 界面, 然后参考下面的参数说明设置 Room Gui, Gui界面主要多了日志监控和邮件通知等功能.

![main][1]

# 创建 Room

推荐使用上面的 `Room Gui`, 这里介绍手动运行 `Room`:

Room 是 ChatRoom 的连接调度器和监控器，所有的 User 的连接行为都是由 Room 来进行调度，所有的 User 都会与 Room 连接.

当 User 与 Room 断开连接后，与其他 User 的连接不受影响，等待 Room 恢复后，所有的 User 会与 Room 再次建立连接.

在开始运行集群前，需要先把 `Room` 运行起来！

    from ChatRoom import Room

    # 创建 room
    room = Room()

创建 `Room` 会在当前文件夹新建 `.Room` 文件夹.

**默认创建 `Room` 建立在本机，不设置密码，不对用户有任何限制.**

## Room 参数文档
    """
    文档:
        创建一个聊天室

    参数:
        ip : str
            聊天室建立服务的IP地址
        port : int (Default: 2428)
            端口
        password : str (Default: "Passable")
            密码
        log : None or str (Default: "INFO")
            日志等级
                None: 除了错误什么都不显示
                "INFO": 显示基本连接信息
                "DEBUG": 显示所有信息
        user_napw_info(UNI) : dict (Default: {})
            用户加密密码信息字典, 设定后只有使用正确的用户名和密码才能登录服务端
            不指定跳过用户真实性检测
            使用 hash_encryption 函数生成需要的 user_napw_info
        blacklist : list (Default: [])
            ip黑名单, 在这个列表中的ip会被聊天室集群拉黑
        encryption : bool (default True)
            是否加密传输, 不加密效率较高
        server_user_list(SUL) : list (Default: [])
            服务端用户列表, 默认为空不开启功能, 设置该变量后
            该变量列表之外的用户将不在互相连接, 所有用户都会连接该变量内设置的用户
        safe_path_list : list(default ["DEFAULT_SAFE_PATH"])
            安全文件夹, 文件操作只能在这个列表中的文件中操作
    """

### ip
服务ip, 默认尝试获取本机本地ip, 多网卡下可能和预期不同, 需要手动填写指定.

    ip = "192.168.xxx.xxx"

### port
服务端口, 默认2428.

    port = 2428

### password
Room 密码, 默认 "Passable".

    password = "Passable"

### log
日志等级, 默认 "INFO":
- None: 除了错误什么都不显示
- "INFO": 显示基本连接信息
- "DEBUG": 显示所有信息

    log = "INFO"

### user_napw_info
用户密码哈希信息, 默认为空不限制, 采用 `bcrypt` 算法生成的用户密码信息, 设定这个值保证用户不会被冒充

    from ChatRoom import hash_encryption

    # 使用 hash_encryption 函数生成用户密钥HASH字典, 传入明文, 返回HASH密文
    user_napw_info = hash_encryption(
        {
            # 用户名 用户密码
            'Foo' : "123456",
            'Bar' : "abcdef",
        }
    )

    """
    # 得到UNI字典
    >> user_napw_info
    {
        'Foo': b'$2b$10$qud3RGagUY0/DaQnGTw2uOz1X.TlpSF9sDhQFnQvAFuIfTLvk/UlC',
        'Bar': b'$2b$10$rLdCMR7BJmuIczmNHjD2weTn4Mqt7vrvPqrqdTAQamow4OzvnqPji'
    }
    """
这样, 只有Foo用户知道他的密码为 "123456", 那么其他用户是无法冒充Foo用户的.

### blacklist
ip 黑名单列表, 默认为空, 在这个列表中的ip会被聊天室集群拉黑

    blacklist = ["192.168.0.100", "192.168.0.110"]

### encryption
是否加密传输, 默认开启加密, 不开启加密略微提升传输效率, 主要是 AES 加密的损耗

    encryption = True

### server_user_list
服务端用户名称列表, 默认为空不开启功能

集群的默认连接方式是多对多的连接, 就是每个 `User` 都会连接其他能连接上的 `User`.

如果设置了该变量后, 那么该列表外用户会连接该列表内用户, 该列表内用户会互相连接.

    # 如集群有5用户 U1, U2, U3, U4, U5, 设置如下
    server_user_list = ["U1", "U2"]
    # 那么 U1 和 U2 会互相连接, U3, U4, U5 会连接 U1 和 U2, U3, U4, U5 不会互相连接

### safe_path_list
安全文件目录列表, 文件传输功能若设置了该变量, 那么所有允许传输的文件必须在安装文件目录下, 如果传输了非法的文件, 会报一个警告异常!

    safe_path_list = ["G:/abc/"]

# 注意

`Room` 应该搭建在所有 `User` 都能访问的机器上，然后 `User` 根据自身的情况设置好参数，以后无论程序重启、离线、上线导致该 `User` 断开连接，其他 `User` 都会自动处理，在该 `User` 重新连接到集群中时，`Room` 会重新调度连接该 `User`.

  [1]: https://raw.githubusercontent.com/EVA-JianJun/GitPigBed/master/blog_files/img/room_app_main.png
