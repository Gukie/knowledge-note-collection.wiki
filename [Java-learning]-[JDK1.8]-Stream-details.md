## refer
- https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html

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
