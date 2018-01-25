## refer
- https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html
- http://www.logicbig.com/tutorials/core-java-tutorial/java-util-stream/lazy-evaluation/ (stream lazy analysis)

## Stream跟Collection的区别

- No storage. A stream is not a data structure that stores elements; instead, it conveys elements from a source such as a data structure, an array, a generator function, or an I/O channel, through a pipeline of computational operations.
> - MyNote: Stream不是一个数据结构，它不存储数据

- Functional in nature. An operation on a stream produces a result, but does not modify its source. For example, filtering a Stream obtained from a collection produces a new Stream without the filtered elements, rather than removing elements from the source collection.
> - MyNote: Stream只会从数据源(collection或者其他的数据结构)中获取数据，对Stream中的元素的操作，不会影响到源数据

- Laziness-seeking. Many stream operations, such as filtering, mapping, or duplicate removal, can be implemented lazily, exposing opportunities for optimization. For example, "find the first String with three consecutive vowels" need not examine all the input strings. Stream operations are divided into intermediate (Stream-producing) operations and terminal (value- or side-effect-producing) operations. Intermediate operations are always lazy.
> - MyNote: 中间的Sream是以lazy的方式进行工作的，因为它要等前面的Stream完成了，它才能获取到数据源

- Possibly unbounded. While collections have a finite size, streams need not. Short-circuiting operations such as limit(n) or findFirst() can allow computations on infinite streams to complete in finite time.
> - MyNote: Stream可以是无界的，即可以不需要预先制定size. 而Collection需要

- Consumable. The elements of a stream are only visited once during the life of a stream. Like an Iterator, a new stream must be generated to revisit the same elements of the source.
> - MyNote: Stream中的元素，只能访问一次，而不能重复访问. 而Collection中的元素可以


## Stream operations and pipelines
- Stream Operation 分两种，intermediate 和 terminal operation. 他们组成一个 stream pipeline
- intermediate Stream operation，又非 stateful跟stateless两种. 有状态的(stateful)，在遍历的时候，需要知道在Stream中的上一个看到的元素的状态； 无状态的(stateless)则不需要
- intermediate Stream operation，是以lazy模式工作的，它只有在 terminal Stream operation被调用的时候才会开始工作. 
> - 这样可以先定义一个stream，等数据准备好了之后，再调用stream的terminal operation，进行执行
> - 原文： Processing streams lazily allows for significant efficiencies; in a pipeline such as the filter-map-sum example above, filtering, mapping, and summing can be fused into a single pass on the data, with minimal intermediate state. Laziness also allows avoiding examining all the data when it is not necessary; for operations such as "find the first string longer than 1000 characters", it is only necessary to examine just enough strings to find one that has the desired characteristics without examining all of the strings available from the source. (This behavior becomes even more important when the input stream is infinite and not merely large.)
