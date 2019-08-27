[UnitOfWork] 默认使用连接名为DefaultDataString 的数据库库连接,并开启事务

[UnitOfWork(false)] 不使用事务

[UnitOfWork("dbstr")] 打开连接名为dbStr的数据库,并开启事务


Service,Repository结尾的类自动打开数据库

