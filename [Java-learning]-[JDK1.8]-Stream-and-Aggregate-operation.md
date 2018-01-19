## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#use-case

## code analysis

```
roster
    .stream()
    .filter(
        p -> p.getGender() == Person.Sex.MALE
            && p.getAge() >= 18
            && p.getAge() <= 25)
    .map(p -> p.getEmailAddress())
    .forEach(email -> System.out.println(email));
```

- filter,map, forEach 都是 aggregate operation, aggregate operation从stream中处理数据，而不是直接从 collection中
- stream, 不是一种数据结构，它是元素的一个序列，它会通过 pipeline 运输数据，相当于是一个数据传输的载体.
- pipeline，是stream operation的一个序列，这个例子中，它是： filter-map-forEach

原文如下：
- The operations filter, map, and forEach are aggregate operations. 
- Aggregate operations process elements from a stream, not directly from a collection (which is the reason why the first method invoked in this example is stream). 
- A stream is a sequence of elements. Unlike a collection, it is not a data structure that stores elements. Instead, a stream carries values from a source, such as collection, through a pipeline. 
- A pipeline is a sequence of stream operations, which in this example is filter- map-forEach. 
- In addition, aggregate operations typically accept lambda expressions as parameters, enabling you to customize how they behave.