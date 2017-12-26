## refer
- https://redis.io/topics/transactions
- https://github.com/antirez/redis-doc/issues/734

事物的流程

```
WATCH 
...
MULTI
...
EXEC
```

## Watch

WATCH的作用是： 
- 让 **EXEC** 命令在条件满足的时候才执行，否则不执行，
- 即：只有在MULTI前，被WATCH的key没有被修改过，**EXEC**才会被执行(即事务才会被执行，否则不执行)

Basic tips
- WATCH同一时刻，可以监听多个 key
- WATCH的作用范围是： **从WATCH开始，到EXEC位置**
- WATCH何时失效： 
>1. EXEC命令执行了
>2. Redis connection 丢失了/断开了
>3. 使用了UNWATCH命令

如果监听的key在 
```
Watch
...
MULTI
```
之间有变更，transaction就会失败，EXEC会返回 **nil**表示失败。

如果key是在
```
MULTI
...
EXEC
```
这期间有变化，那么是会成功的

refer: https://github.com/antirez/redis-doc/issues/734
>MULTI/EXEC introduce a transaction. Commands are only executed on EXEC.
Everything before MULTI is executed right away.
WATCH is explicitely used to mark keys used in a transaction. If you edit the key outside of the transaction it is clearly modified, no matter who modified it.
That's why I think the current behaviour is just fine and the documentation can be a bit more clear on this.
