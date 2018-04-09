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

## REPLICATION
- Replication SYNC strategy: disk or socket

## Limit

## AOP and RDB

## Cluster 