## refer
- https://dev.mysql.com/doc/refman/5.5/en/index-btree-hash.html#hash-index-characteristics

## 遵循的原则
建立索引的列的值，要尽量小. 这样会使索引文件更小,同时内存中也可以装载更多的索引键

## B-Tree特征
- 用的最多
- 数据存储是有序的，适合范围查找
- 对ORDER BY/ Group BY 比较实用

## hash 特征
使用Hash算法的索引，就会使用 Hash的一个特性，查找非常快. 可以作为 key-value 的应用场景

具有以下特征
- 可用于 = 或者 <> 两个操作，而且速度会非常快. 
- 不能被用于 范围的查找，比如 大于, 小于，某个范围. 这些操作都不行
- 只能全匹配，即不能像 BTree的index 一样可以 leftmost匹配
- Hash算法的索引，是无序的，所以不能提升 ORDER BY的速度

Addtion:
- hash存储的方式： <hash-value,数据存储地址>
- hash，搜索方式，是先计算hash值，找到对应的slot，然后再进行值的比较
- Hash的特点是，查找快，能迅速的缩小查找范围. 
- hash index，也是可能找到多个值的，因为： 可能会出现多个数据的hash值是相同的.(这就是所谓的hash冲突) 

应用场景：
- 当某些列的值，比较长，但是有需要进行频繁的比较时，可以对其建立索引. 但是如果直接对其建索引，索引会很大，占用的空间也相应的变大. 最好的方式是对那一列的值进行 hash，然后再将hash的值存储在一个新的列上，并对新的列建立索引.
比较的时候，就用新的列，然后再加上对应的值

比如： 
>- 需要对 url进行比较，一般url都是类似:'https://github.com/Gukie/knowledge-note-collection/wiki'
>- 对url的查询，或者建立索引，都是比较耗费资源的. 可以建立一个新的列: url_crc, 计算的方式可以采用 url_crc= CRC(url)
>- 对 url_crc 建立索引，然后算法选择： hash
>- 建立存储过程，在对url进行create/update操作的时候，对url_crc进行update

- 需要对某一列进行快速匹配的场景



