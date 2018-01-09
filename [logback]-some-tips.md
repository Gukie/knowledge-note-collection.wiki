## refer
- https://logback.qos.ch/manual/architecture.html

## Performance tips

- 关闭消息
>You can turn off logging entirely by setting the level of the root logger to Level.OFF

- 消息体的拼接
消息的拼接的时候，不要这么写：
```
x.debug("Entry number: " + i + "is " + entry[i]);
```
采用这种方式：
```
x.debug("Entry number: {} is {}", i, entry[i]);
```