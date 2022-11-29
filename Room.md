## 创建 Room

`Room` 是 `ChatRoom` 的核心，所有的 `User` 的连接行为都是由 `Room` 来进行调度，可以把 `Room` 理解为一个小型的服务端，所有的 `User` 都会与 `Room` 连接.

当 `User` 与 `Room` 断开连接后，其他 `User` 的连接不受影响，等待 `Room` 恢复后，所有的 `User` 会与 `Room` 再次建立连接.

在开始运行集群前，需要先把 `Room` 运行起来！

    from ChatRoom import Room

    # 创建room
    room = ChatRoom.Room()

**默认 `Room` 建立在本机，不设置密码，不对用户有任何限制.**

### Room 文档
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
        safe_path_list : list(default [])
            安全文件夹, 文件操作只能在这个列表中的文件中操作
    """
