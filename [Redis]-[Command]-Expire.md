## Refer
- https://redis.io/commands/expire

## 机制

- expire的时候，会设置一个 **absolute Unix timestamp**时间，即： 
```
absoluteExpireTime = currentTime+expiretime
```

- Redis有两种方式会去检查：
> - 被动的. 该方式是：当有客户端访问该key的时候，会去检查当前时间是否已经超过该key所设置的**absoluteExpireTime **了，如果超过了就删除
>- 主动的。该方式的工作方式是：
>>- Redis 会主动去检查所有被标记为 expired的key.
>>- 频率是：一秒钟20次
>>- 何时回触发： 当keyspace中的key，有超过25%都标记为expired的时候

## 应用
可以用expire去采集用户对网站的那些信息感兴趣，进行建模，然后再做一些精准推送.（Navigation Session）

