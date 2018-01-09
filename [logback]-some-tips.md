## refer
- https://logback.qos.ch/manual/architecture.html

## Performance tips

- 关闭消息
>You can turn off logging entirely by setting the level of the root logger to Level.OFF

因为各个等级的大小，是通过他们的值来定义的：
```
public final class Level implements java.io.Serializable {

  private static final long serialVersionUID = -814092767334282137L;

  public static final int OFF_INT = Integer.MAX_VALUE;
  public static final int ERROR_INT = 40000;
  public static final int WARN_INT = 30000;
  public static final int INFO_INT = 20000;
  public static final int DEBUG_INT = 10000;
  public static final int TRACE_INT = 5000;
....
```

- 消息体的拼接
消息的拼接的时候，不要这么写：
```
x.debug("Entry number: " + i + "is " + entry[i]);
```
采用这种方式：
```
x.debug("Entry number: {} is {}", i, entry[i]);
```