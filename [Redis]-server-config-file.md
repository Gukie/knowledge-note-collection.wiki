The following info is fetched from reading the config file

## 1.NETWORK
### 1.1. Server 跟 client之间的连接的保持时间
当一个client闲置了一定的时间后，server会关闭与其的connection. 该配置可通过 以下配置来进行
```
timeout #{second}
```
以下配置，表示不会关闭连接
```
timeout 0
```

### 1.2. TCP keepalive
用于检测 client端是否已经 挂了. 如果非0的话，该配置会生效. 否则不生效
```
tcp-keepalive 0
```
***

## 2. GENERAL

### 2.1. 后台进程的设置
redis默认不是以一个后台进程在运行的，如果想让redis以一个后台进程在运行，需要设置
```
daemonize yes
```
windows下是设置不了该配置的

### 2.2. 配置redis的进程文件
```
pidfile {user-defined-pid-file-location}
```
默认是:
```
pidfile /var/run/redis.pid
```


### 2.3. redis server日志
- 等级配置
```
loglevel notice/debug/verbose/warning
```
- 日志文件配置
```
logfile {log-file-location}
```

### 2.4. 设置redis server中 数据库的数量
```
databases {databaseNum}
```
databaseNum 默认是 0.
设置之后，每一次连接可以选择数据库，数据库的ID取值范围为: **0 -({databaseNum}-1) **

***
## 3. SNAPSHOTTING
-3.1. 保存数据库到磁盘的频率设置
```
save <seconds> <changes>
```
在<seconds>的时间范围内，数据库发生了<changes>次的修改，就会将DB写入到磁盘中
```
save 300 10
```
300秒(即5分钟)内,DB有10次的修改，就触犯一次save. 如果以下配置如果出现在所有的save配置的最后，save配置将不会生效
```
save ""
```
-3.2. 写入snapshot失败, 会阻止redis的写
当将 RDB的snapshot写入磁盘失败发生时，redis默认会不接收写入的操作，这个问题对用户来说，很难发现. 
可以通过以下配置来让redis继续工作，不受snapshot writing fail的影响.
```
stop-writes-on-bgsave-error no
```
-3.3. 写文件时，文件目录跟文件名
>> - 文件的目录(AOF的文件也会写在该目录下面), 以下为默认配置
```
dir ./
```
>>-3.4. 镜像文件的文件名，以下为默认配置
```
dbfilename dump.rdb
```
***

## 4.REPLICATION
Redis的主从的工作方式是：
>>- 异步的. 从Master将数据同步到Slave中，是异步进行的
>>- 

-4.1. 将一个Redis声明为另一个Redis的Slave
```
slaveof <masterip> <masterport>
```
- 4.2. 当 Salve跟Master失去联系时, Slave会如何工作
>>- 当 slave-serve-stale-data被设置为yes时，slave会继续为client提供数据，可能提供的数据是过时的，或者是空的(第一次同步的时候)
>>- 当 slave-serve-stale-data被设置为no时，除了**INFO**和**SLAVEOF**两个命令外，其他命令都会收到错误信息:"SYNC with master in progress"

以下配置项，为默认配置
```
slave-serve-stale-data yes
```
- 4.3. 默认的，Slave是只读的
从 Redis 2.6之后，Slave默认是只读，不能写. 因为当Slave从Master同步数据后，写入Slave中的数据将会被覆盖，没必要配置成可写的，反而会造成一些数据混乱.
```
slave-read-only yes
```

- 4.4. Slave如何从Master同步数据
当一个新的Slave或者由于某些原因丢失了一端时间的Slave重新连接上来，需要进行 **全量同步**. 其他的可以进行**增量同步**

同步的过程，是将RDB file从Master传输到Slave. 传输的方式有两种:
>>- Diskless (该方式目前还在试验中)
>>>- 该方式是直接将RDB file数据写到slave socket，不经过磁盘. 
>>>- 采用这种方式，Slave的数据会比较的新，但需要的带宽资源比较多. 在磁盘资源紧张，带宽资源宽裕的情况下，该方式相比另一种方式来说，works better.
>>>- 可以通过设置以下方式进行，让Master在同步RDB file之前，等待一段时间
```
repl-diskless-sync-delay 5
```
>>- Disk-backed (默认为该方式)
>>> - 该方式会将 RDB file写入到磁盘中，然后从Master同步数据到Slave的时候，会从磁盘中读取. 
>>> - 这样一来，Master可以一次性服务多个Slave. 因为在将RDB file写入到磁盘的工作没哟结束的时候， Slave会进入一个队列进行等待.
>>> - 所以这种方式，Slave的数据会比较的就

- 4.5. RDB file的一些设置
>> - RDB file的大小设置
backlog-size设置的越大，slave跟Master失去联系的时间可以越长.等slave复活过来的时候，可以不执行一次**全量同步**，而是可以从 backlog中进行一次**增量同步**
```
repl-backlog-size 1mb
```
>> - RDB file在Master中存活的时间
当没有Slave跟Master相连接的时候， backlog在Master中存活的时间
```
repl-backlog-ttl <time-to-live>
```
如果 <time-to-live>被设置为0，认为是不会删除backlog文件

- 4.6. Slave可参与Master的竞选
当Master挂了的时候，Redis会选举一个Slave出来当Master. 选举的时候，**slave-priority**越小的Slave，被选为Master的概率越大. 默认所有的Slave被选为Master的权重都是一样的，即100. 

```
slave-priority 100
```


## Security
Redis Server可以做一些安全设置，以保护自己的数据.

- 鉴权
如果要求client端需要密码才能进行一些操作，可以配置如下
```
requirepass foobared
```

- 重命名 command的名字
Redis还可以对Command进行重命名，这样没有授权的client，就不能正确使用command的. 这个需要慎重，因为AOF之后，Master跟Slave同步可能会出现问题
```
rename-command <command-name> <command-new-name>
```
如果配置成以下方式, 对应的<command-name>将会被不可用
```
rename-command <command-name> ""
```


## Limit
- 最大client连接数
超过最大client连接数时，Redis Server会拒绝连接，并跑出异常"max number of clients reached"
```
maxclients <user-defined-max-clients>
```

- 内存回收策略
设置最大内存
```
maxmemory <bytes>
```
当达到最大内存时，会采用一定的策略进行内存回收. 
回收的时候，会一次性去特定数量的keys，然后进行比较，然后回收

```
maxmemory-samples 5
```
假如回收的策略是： LRU，那么当达到内存上限时，会取5个keys，然后对这个5个keys进行比较，回收那个最少使用的key
***
## AOF(Append Only File) and RDB

snapshot会将数据定时的写入到磁盘中.
但是在这个interval中，可能会发生各种难预料的问题，导致Redis挂掉或者数据丢失. AOF就是为了弥补Snapshot的这个缺陷而设计的.

```
// 是否打开AOF，默认是关闭的
appendonly no

// AOF的文件名
appendfilename "appendonly.aof"
```

- 将数据写到磁盘的几种模式
将data从OS的缓存中写入到磁盘中，会调用 fsync(). 该方法会告诉操作系统将缓存中的数据flush到磁盘中，不要在等待更多的数据了. Redis支持三种写的模式：
>>- 1. no: 不要调用fsync()，让OS自己在合适的时间点将数据写入到磁盘中. 这种方式会更快
>>- 2. always: 每一次的write都调用fsync，将数据写入到磁盘中. 这种方式比较慢，但是更安全
>>- 3. everysec: 一秒钟调用一次. 这是前面两种方式的折中方案，也是默认的方案

由于一旦调用了fsync()之后，OS就不能再进行其他的write了. 如果fsync的时间过长，将会影响snapshot的正常操作.
为了解决这个问题，可以做如下配置，让 BGSAVE 或者BGREWRITEAOF的时候，fsync不能被调用
```
no-appendfsync-on-rewrite no
```

- AOF文件损坏
当服务器突然断掉，AOF在写的过程中，可能是一个不完整的. Redis 有一个配置，用于处理AOF文件出现问题的时候，Redis重启时的表现
```
aof-load-truncated yes
```
当Redis重启的时候，会尽量多的加载AOF中的内容，然后再crash的地方报告一个log给用户，让用户知道刚才发生了什么. 
```
aof-load-truncated no
```
当设置为no的时候，Redis会拒绝启动，这时候就需要使用 "redis-check-aof" 对AOF文件进行修复，等修复好之后，再重启Redis


## Cluster 