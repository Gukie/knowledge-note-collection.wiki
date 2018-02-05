## refer
- https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html

## Some note

#### 1. Non-interference
- Stream data source is not allowed to changed during execution except its Spliterator reports CONCURRENT 

#### 2. 对stream的操作，最好是无状态，以免引入同步，从而失去 stream带来的并行运算的优势

能不同步，就尽量不要同步，毕竟同步是会耗费很多的额外资源. 



## Ordering

对于 parallel Stream来说，如果用户不关心结果的顺序，
对于那些 ordered的数据，可以调用unordered()，对于有状态的operation或者terminal operation，这样可以提高并行计算的性能
原文:
>In cases where the stream has an encounter order, but the user does not particularly care about that encounter order, explicitly de-ordering the stream with unordered() 
may improve parallel performance for some stateful or terminal operations.


## Reduction operations

Java 8 之前:
```
		int sum = 0;
		for (int x : numbers) {
		   sum += x;
		}
```
Java 8之后：
```
		 int sum = numbers.stream().reduce(0, (x,y) -> x+y);
```
	OR
```
		int sum = numbers.stream().reduce(0, Integer::sum);
```
	
Reduction operation相比之前的写法的好处是：
1. Java8之前的 ，多线程的时候，需要对sum进行 同步的处理，因为它是 共享对象
2. Java8的写法，developer可以不需要进行 同步的处理，JDK内部已经处理好了


```
 <R> R collect(Supplier<R> supplier, -- 最后输出的结果
               BiConsumer<R, ? super T> accumulator, -- 将input element放到一个中间容器中
               BiConsumer<R, R> combiner); -- 将两个容器里的数据，融合到一个新的容器中
			   		   
```


## Reduction, concurrency, and ordering
	stream.collect(Collector) 只有在满足以下情况下才会使用 concurrent reduction：
		1. stream 是 parallel
		2. collector 有 Collector.Characteristics.CONCURRENT标识
		3. stream 是无序的 或者 collector有 Collector.Characteristics.UNORDERED 的标识
		
	NOTE:
		1. 并行的reduction的结果是无序的，即：结果集中的数据，跟数据源中的 数据的顺序是不一致的		
		2. Stream的无序，可以使用  BaseStream.unordered() 来确保