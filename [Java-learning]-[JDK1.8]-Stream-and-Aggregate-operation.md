## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#use-case
- https://docs.oracle.com/javase/tutorial/collections/streams/index.html#differences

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

- filter,map, forEach 都是 aggregate operation, aggregate operation从stream中获取并处理数据，而不是直接从 collection中
- filter，map属于 intermediate operations，它们会产生一个新的stream，继续往下流；而 forEach，属于 terminal operation
- stream, 不是一种数据结构，它是元素的一个序列，相当于是一个数据传输的载体.
- pipeline，是stream operation的一个序列，这个例子中，它是： filter-map-forEach

原文如下：
- The operations filter, map, and forEach are aggregate operations. 
- Aggregate operations process elements from a stream, not directly from a collection (which is the reason why the first method invoked in this example is stream). 
- A stream is a sequence of elements. Unlike a collection, it is not a data structure that stores elements. Instead, a stream carries values from a source, such as collection, through a pipeline. 
- A pipeline is a sequence of stream operations, which in this example is filter- map-forEach. 
- In addition, aggregate operations typically accept lambda expressions as parameters, enabling you to customize how they behave.


## aggregate operation跟 Iterator的区别
aggregate operation，比如 forEach, 很像iterator. 但它们也有一些区别：

- aggregate operation跟 Iterator的相同之处是： 数据源都是集合中，并且该集合是应用程序提供的
- aggregate operation跟 Iterator的不同之处是：对集合数据如何轮询.
  >
  - Iterator是应用程序需要实现如何进行轮询; 因此这种方式的轮询，只能是顺序的
  - 而aggregate operation 是由JDK决定如何轮询； 这样可以利用机器的并行处理能力，将大问题切割成小的问题，并行处理，最后将结果进行合并.这样会更快，也更能充分利用机器的性能.

- aggregate operation，是从stream中获取数据并进行处理的，而非直接从collection;正因为此，aggregate operation也叫作 stream operation
- aggregate operation的参数，可以通过 lambda 表达式自定义，更灵活
  
