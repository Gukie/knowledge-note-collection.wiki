## refer
- https://redis.io/topics/transactions
- https://github.com/antirez/redis-doc/issues/734

## 1. 事物的流程

```
WATCH 
...
MULTI
...
EXEC/DISCARD
```
***
## 3. Some tips

- 各个事务之间，是相互隔离的. 执行的时候，是串行执行
- MULTI命令，表示事务的开始
- MULTI之后，EXEC/DISCARD之前的命令，都会被放到一个队列里去
- EXEC的时候，会从队列中取出命令，然后一个一个执行，命令的获取顺序是:**FIFO**

- 错误的处理
> - MULTI 之后，EXEC 之前的命令，如果出现语法错误，该transaction将会被 终止掉(abort)
> - 如果 命令放进了队列，但是在EXEC执行的时候，错误了，那么其他命令不受影响，会继续执行，只是当前命令失败了

- **Redis没有 Rollback 功能.所以开发人员需要自己handle错误**

***
## 3.Watch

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

***
## 4. 整体的流程

![](http://on-img.com/chart_image/5a41ec6de4b0909c1aa6e489.png)