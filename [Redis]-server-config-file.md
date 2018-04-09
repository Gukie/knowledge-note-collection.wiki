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
- 保存数据库到磁盘的频率设置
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
- 写入snapshot失败, 会阻止redis的写
当将 RDB的snapshot写入磁盘失败发生时，redis默认会不接收写入的操作，这个问题对用户来说，很难发现. 
可以通过以下配置来让redis继续工作，不受snapshot writing fail的影响.
```
stop-writes-on-bgsave-error no
```
- 写文件时，文件目录跟文件名
>> - 文件的目录(AOF的文件也会写在该目录下面), 以下为默认配置
```
dir ./
```
>>- 镜像文件的文件名，以下为默认配置
```
dbfilename dump.rdb
```



## REPLICATION
- Replication SYNC strategy: disk or socket

## Limit

## AOP and RDB

## Cluster 