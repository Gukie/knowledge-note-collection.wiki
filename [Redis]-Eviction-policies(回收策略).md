## refer
- https://redis.io/topics/lru-cache

##1. maxmemory 配置
- 64位系统中， maxmemory默认是被设置为0的，表示：没有内存限制
- 32位系统中，maxmemory默认被设置为3GB
- 在 redis.conf 配置文件中，可以配置 maxmemory, 当redis的内存使用量达到该值的时候，就会触发 回收策略

## 2. Eviction policies( 回收策略)
LRU(Least Recently Used)
当要执行一个command的时候，内存不够的时候，回收key，以腾出memory来给command使用

目前有以下回收策略：
- noeviction
>当达到maxmemory的时候，不回收，直接返回给客户端错误
- allkeys-lru
>在所有的key中，回收最少使用到的
- volatile-lru
>在所有的被设置为 expire的key中，将那些最少使用的key回收掉
- allkeys-random
>在所有的key中，随机回收
- volatile-random
>在所有的被设置为expired的key中，随机回收
- volatile-ttl
>在所有的被设置为expired的key中，回收那些 TTL(Time To Live) 最短的

如果没有expired的key，而policy又是以下之一： volatile-lru, volatile-random 或者 volatile-ttl 
那么就会表现的跟 noeviction 一样, 直接返回错误给client


## 3.选择policy 的一些tips

- allkeys-lru
> - 适用于按照访问量来显示数据的场景. 这样被访问少的数据，会被清理掉
> - 如果不确定使用哪个，请使用 allkeys-lru
> - 由于将key设置为expire，需要消耗额外的内存，所以 **allkeys-lru**可以更节省内存
>>It is also worth to note that setting an expire to a key costs memory, so using a policy like allkeys-lru is more memory efficient since there is no need to set an expire for the key to be evicted under memory pressure.
- allkeys-random 
> 如果所有的 key的被命中的概率都一样的时候
- volatile-ttl 
> 当需要按照ttl来区分不的时候

## 4. 回收策略如何工作的
- 客户端运行一个新的command，结果就是：更多的数据会被加载到内存中
- Redis检查内存的使用情况，当达到 maxmemory阈值的时候，就根据 回收策略 回收keys
- 腾出内存之后，继续运行command