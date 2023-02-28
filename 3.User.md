# 创建 User

    from ChatRoom import User

    user_foo = User(
            user_name="Foo",
    )

创建 `User` 会在当前文件夹新建 User 用户名的如 `.Foo` 文件夹.

## User 参数文档

`User` 的配置会稍微复杂点，毕竟 `User` 需要告诉 `Room` 自身的一些信息，而这些信息需要开发者按需提供.

    """
    文档:
        创建一个聊天室用户

    参数:
        user_name : str
            用户名
        user_password : str (Default: "")
            用户密码
        room_ip : str (Default: "127.0.0.1")
            需要连接的聊天室ip, 默认为本机ip
        room_port : int  (Default: 2428)
            需要连接的聊天室端口
        room_password : str (Default: "Passable")
            需要连接的聊天室密码
        local_ip : str (Default: "")
            本机局域网ip,不填写系统自动获取,可能会获取到不正确的网卡本地ip
        public_ip : str (Default: "")
            如果本机拥有公网ip填写public_ip后本机被标记为公网ip用户
            除了内网互联其他用户连接本用户都将通过此公网ip进行连接
        server_port : int (Default: ramdom)
            本机消息服务对外端口, 默认为 0 系统自动分配
            请注意需要在各种安全组或防火墙开启此端口
        lan_id : str (Default: "Default")
            默认为"Default", 局域网id, 由用户手动设置
            同一局域网的用户请设定相同的局域网id, 这样同一内网下的用户将直接局域网互相连接
        log : None or str (Default: "INFO")
            日志等级
                None: 除了错误什么都不显示
                "INFO": 显示基本连接信息
                "DEBUG": 显示所有信息
        password_digits : int (Default: 16)
            密码位数, 默认16位
        encryption : bool(default True)
            是否加密传输, 不加密效率较高
        white_list : list (Default: [])
            用户白名单 : 如果设置白名单,只有白名单内的用户可以连接
        black_list : list (Default: [])
            用户黑名单 : 如果设置黑名单,黑名单内的用户不可连接
        safe_path_list : list(default [".user_name/DEFAULT_SAFE_PATH"])
            安全文件夹, 文件操作只能在这个列表中的文件目录中操作
        log_config_file : str (Default: ".user_name/LOG_CONFIG.py")
            日志配置文件路径 : 配置当前user的日志id信息
    """

### user_name
用户名, 必要参数, 命名要符合变量命名规则, 推荐使用全英文加数字后缀.

    user_name = "Foo"

### user_password
用户密码, 不填默认随机

    user_password = "abc123"

### room_ip
room 服务ip, 默认本机本地ip, 多网卡下可能和预期不同, 需要手动填写指定.

    room_ip = "192.168.xxx.xxx"

### room_port
room 服务端口, 默认2428.

    room_port = 2428

### room_password
room 密码, 默认 "Passable".

    room_password = "Passable"

### local_ip
本机局域网ip,不填写系统自动获取,可能会获取到不正确的网卡本地ip.

    local_ip = "192.168.xxx.xxx"

### public_ip
公网ip, 默认为空, 表示不拥有公网ip.

    public_ip = "xxx.xxx.xxx.xxx"

如果本机拥有公网ip填写public_ip后本机被标记为公网ip用户, 除了内网互联其他用户连接本用户都将通过此公网ip进行连接

### server_port
User 服务端口, 默认系统随机分配.

    server_port = 10000

请注意需要在各种安全组或防火墙开启此端口

### lan_id
局域网id, 需要手动设置, 默认都一样为 "Default".

    lan_id = "NET_A"

同一局域网的用户请设定相同的局域网id, 这样同一内网下的用户将直接局域网互相连接

### log
日志等级, 默认 "INFO":
- None: 除了错误什么都不显示
- "INFO": 显示基本连接信息
- "DEBUG": 显示所有信息

    log = "INFO"

### password_digits
密码位数, 默认16位.

    password_digits = 16

### encryption
是否加密传输, 默认开启加密, 不开启加密略微提升传输效率, 主要是 AES 加密的损耗

    encryption = True

### white_list
用户名称白名单列表, 默认为空, 只有白名单内的用户可以连接.

    white_list = ["Bar", "Too"]

### black_list
用户名称黑名单列表, 默认为空, 黑名单内的用户不可连接.

    black_list = ["Too"]

### safe_path_list
安全文件目录列表, 文件传输功能若设置了该变量, 那么所有允许传输的文件必须在该文件目录下, 如果传输了非法的文件, 会报一个警告异常!

    safe_path_list = ["G:/abc/"]

### log_config_file
日志配置文件路径, 默认为当前目录下 `LOG_CONFIG.py`.

    log_config_file = "G:/abc/MY_LOG_CONFIG.py"

# 注意
需要注意的有 `public_ip`、`server_port`、`lan_id` 三个参数

* 具有公网IP的机器才需要设置 `public_ip`
* 有些机器的环境有安全组或防火墙什么的，需要放通相应的端口，所以此类机器需要指定 `server_port`
* 在同一局域网内的用户指定为相同的 `lan_id` ，好让他们互相使用局域网直接互相连接

新建 `User` 会默认新建 `LOG_CONFIG.py` 日志文件.
