## Refer
- http://www.cnblogs.com/0201zcr/p/5942748.html
- https://redis.io/topics/distlock

Redis中实现分布式锁的算法，叫做：**Redlock**

## RedLock算法的基本实现

设： 有N个 Redis Node

- 获取当前时间
- 对每个Redis 节点都进行加锁操作
- 当获取到 (N/2 +1)个节点的锁时，则认为 客户端成功获取锁. 锁的有效时间 = ( 初始的有效时间 - 获取锁消耗掉的时间 ) 
- 如果获取锁失败，将会休息一个 随机时间，然后再重试

## tips
- 分布式锁的设置命令： SETNX (SET if Not eXists的简写)
```
  SETNX key value
  summary: Set the value of a key, only if the key does not exist
  return: 1: succeed. 0: failed  

```
- 获取每一个 Node的锁的时候，都会有一个超时时间，如果超过该时间还没有获取到该Node的锁，就会去获取下一个Node的锁.这样可以防止死锁的发生（比如当前Node挂掉了）
- 获取每一个 Node的锁的时候，都会生成一个随机数value. 以便在删除的时候，只删除自己Node上的锁，而不会删除别的Node上的锁

设置Key的时候
```
 SET resource_name my_random_value NX PX 30000
```

删除锁之前获取锁：
```
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

- 当有多个client竞争锁时，需要使用 **GETSET** 命令获取 **old value** 跟当前key的值进行比较，才能确定是否获取到了锁
```
 public synchronized boolean lock() throws InterruptedException {
        int timeout = timeoutMsecs;
        while (timeout >= 0) {
            long expires = System.currentTimeMillis() + expireMsecs + 1;
            String expiresStr = String.valueOf(expires); //锁到期时间
            if (this.setNX(lockKey, expiresStr)) {
                // lock acquired
                locked = true;
                return true;
            }

            String currentValueStr = this.get(lockKey); //redis里的时间
            if (currentValueStr != null && Long.parseLong(currentValueStr) < System.currentTimeMillis()) {
                //判断是否为空，不为空的情况下，如果被其他线程设置了值，则第二个条件判断是过不去的
                // lock is expired

                String oldValueStr = this.getSet(lockKey, expiresStr);
                //获取上一个锁到期时间，并设置现在的锁到期时间，
                //只有一个线程才能获取上一个线上的设置时间，因为jedis.getSet是同步的
                if (oldValueStr != null && oldValueStr.equals(currentValueStr)) {
                    //防止误删（覆盖，因为key是相同的）了他人的锁——这里达不到效果，这里值会被覆盖，但是因为什么相差了很少的时间，所以可以接受

                    //[分布式的情况下]:如过这个时候，多个线程恰好都到了这里，但是只有一个线程的设置值和当前值相同，他才有权利获取锁
                    // lock acquired
                    locked = true;
                    return true;
                }
            }
            timeout -= DEFAULT_ACQUIRY_RESOLUTION_MILLIS;

            /*
                延迟100 毫秒,  这里使用随机时间可能会好一点,可以防止饥饿进程的出现,即,当同时到达多个进程,
                只会有一个进程获得锁,其他的都用同样的频率进行尝试,后面有来了一些进行,也以同样的频率申请锁,这将可能导致前面来的锁得不到满足.
                使用随机的等待时间可以一定程度上保证公平性
             */
            Thread.sleep(DEFAULT_ACQUIRY_RESOLUTION_MILLIS);

        }
        return false;
    }
```

