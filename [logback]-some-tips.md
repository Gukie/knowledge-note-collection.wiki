## refer
- https://logback.qos.ch/manual/architecture.html
- https://logback.qos.ch/manual/configuration.html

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

## Logger 之间是会有一个继承关系的
- 所有的logger，都会继承自 root
- logger "x.y.z", 继承自 logger "x.y", 后者又继承自 logger"x"， 而 logger "x"继承自 root

详见 LoggerContext::getLogger
```
public final Logger getLogger(final String name) {

    if (name == null) {
      throw new IllegalArgumentException("name argument cannot be null");
    }

    // if we are asking for the root logger, then let us return it without
    // wasting time
    if (Logger.ROOT_LOGGER_NAME.equalsIgnoreCase(name)) {
      return root;
    }

    int i = 0;
    Logger logger = root;

    // check if the desired logger exists, if it does, return it
    // without further ado.
    Logger childLogger = (Logger) loggerCache.get(name);
    // if we have the child, then let us return it without wasting time
    if (childLogger != null) {
      return childLogger;
    }

    // if the desired logger does not exist, them create all the loggers
    // in between as well (if they don't already exist)
    String childName;
    while (true) {
      int h = Logger.getSeparatorIndexOf(name, i);
      if (h == -1) {
        childName = name;
      } else {
        childName = name.substring(0, h);
      }
      // move i left of the last point
      i = h + 1;
      synchronized (logger) {
        childLogger = logger.getChildByName(childName);
        if (childLogger == null) {
          childLogger = logger.createChildByName(childName);
          loggerCache.put(childName, childLogger);
          incSize();
        }
      }
      logger = childLogger;
      if (h == -1) {
        return childLogger;
      }
    }
  }
```

## status data
当以下条件满足的时候：
- logback的配置文件找到了
- logback的配置文件也是符合 XML规范的

之后再解析的时候，如果想看到解析的日志，可以在配置文件中配置 debug="true" ，这样会将 status data(解析文件的信息)打印到 控制台上
```
<configuration debug="true"> 

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender"> 
    <!-- encoders are  by default assigned the type
         ch.qos.logback.classic.encoder.PatternLayoutEncoder -->
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="debug">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

## logback启动的时候，寻找配置文件的过程
- 首先在 classpath中寻找 logback-test.xml
- 如果找不到，在 classpath中查找 logback.groovy
- 如果没找到，在 classpath中查找 logback.xml
- If no such file is found, service-provider loading facility (introduced in JDK 1.6) is used to resolve the implementation of com.qos.logback.classic.spi.Configurator interface by looking up the file META-INF\services\ch.qos.logback.classic.spi.Configurator in the class path. Its contents should specify the fully qualified class name of the desired Configurator implementation.

- If none of the above succeeds, logback configures itself automatically using the BasicConfigurator which will cause logging output to be directed to the console.

## logback配置文件的结构

configuration，appender，logger，root

![](https://logback.qos.ch/manual/images/chapters/configuration/basicSyntax.png)


## logger中的 additivity 属性
- 该属性默认为true
- true的会将 log输出到 当前logger以及它的祖先logger中，直到遇到一个additivity为false的logger，或者到root
- false的话，不会将log输出到它的祖先. 



|Logger  &nbsp; &nbsp;Name	 &nbsp; &nbsp;|	Attached  &nbsp; &nbsp;Appenders &nbsp; &nbsp;	|Additivity &nbsp; &nbsp; Flag &nbsp; &nbsp;		|Output Targets	 &nbsp; &nbsp;	|	Comment
| ------------- |:-------------:| -----:|-----:|-----:|
|root				|A1					|not applicable		|A1						|Since the root logger stands at the top of the logger hierarchy, the additivity flag does not apply to it.
|x					|A-x1, A-x2			|true				|A1, A-x1, A-x2			|Appenders of "x" and of root.
|x.y				|none				|true				|A1, A-x1, A-x2			|Appenders of "x" and of root.
|x.y.z				|A-xyz1				|true				|A1, A-x1, A-x2, A-xyz1	|Appenders of "x.y.z", "x" and of root.
|security			|A-sec				|false				|A-sec					|No appender accumulation since the additivity flag is set to false. Only appender A-sec will be used.
|security.access	|none				|true				|A-sec					|Only appenders of "security" because the additivity flag in "security" is set to false.