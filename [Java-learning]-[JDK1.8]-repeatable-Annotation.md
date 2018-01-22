## refer
- https://docs.oracle.com/javase/tutorial/java/annotations/type_annotations.html
- https://docs.oracle.com/javase/tutorial/java/annotations/basics.html
- https://docs.oracle.com/javase/tutorial/java/annotations/repeating.html

## outline
- java 8开始，Annotation可以在任意的地方使用： class，method，field 定义的地方，class 实例化，method调用的地方
- java 8开始，可以通过 @Repeatable 注释，定义一个可以重复使用的注释; 

```

@Repeatable(Schedules.class)
public @interface Schedule {
  String dayOfMonth() default "first";
  String dayOfWeek() default "Mon";
  int hour() default 12;
}

// on the last day of the month and on every Friday at 11:00 p.m (每年的最后一个月，然后在那个月上的每周五的晚上11点)
@Schedule(dayOfMonth="last")
@Schedule(dayOfWeek="Fri", hour="23")
public void doPeriodicCleanup() { ... }
```