## refer
- https://blog.csdn.net/liuhaiabc/article/details/52964781 (原理+通信模式+常用协议)

## basic
1. MQ是一个 consumer/ producer 模式
2. consumer跟producer中间，通过 broker 进行 通信
3. broker的作用，是存储MQ消息

## MQ 机制
- Pub/Sub发布订阅
使用 topic作为通信的载体

![](https://img-blog.csdn.net/20161029155540875?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

- 点对点 (P2P)
使用 队列作为通信的载体
![](https://img-blog.csdn.net/20161029155908055?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)


## MQ的通信协议
- AMQP (Advanced Message Queue Protocol) 常用的协议
- MQTT (Message Queue Telemetry Transport,消息队列遥测传输) 常用于物联网

## 通信模式
- 点对点
- 广播
- Pub/Sub
- cluster
