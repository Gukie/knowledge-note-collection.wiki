## refer
- http://www.cnblogs.com/vajoy/p/5471308.html
- https://www.jianshu.com/p/e94fa7340923


## Redis vs Memcached

Redis 是在 Memcached的基础上创建出来的. 其具备的功能包含memcached的大部分功能，可以认为 Memcached是Redis的一个子集.
- memcached 是完全不支持持久化的， redis内建支持两种持久化方案，snapshot快照和AOF增量Log方式 
- memcached的应用模式中，除了increment/decrement这样的原子操作命令，不存在对事务的支持

## MongoDB
- 一个document一条记录
- 采用BSON方式进行编码/解码
- 有自己的查询优化器，可以优化查询
- MongoDB 提供了全索引支持
- MongoDB有redo log，可将数据丢失控制在100ms范围内

注意：
- MongoDB是非事务性的，不能确保原子性
- MongoDB吃内存比较大。 它会将热数据加载到内存中来

