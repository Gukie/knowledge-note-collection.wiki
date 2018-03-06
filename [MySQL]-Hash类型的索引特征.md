## refer
- https://dev.mysql.com/doc/refman/5.5/en/index-btree-hash.html#hash-index-characteristics

## hash 特征
使用Hash算法的索引，就会使用 Hash的一个特性，查找非常快. 可以作为 key-value 的应用场景

具有以下特征
- 可用于 = 或者 <> 两个操作，而且速度会非常快. 
- 不能被用于 范围的查找，比如 大于, 小于，某个范围. 这些操作都不行
- 只能全匹配，即不能像 BTree的index 一样可以 leftmost匹配
- Hash算法的索引，是无序的，所以不能提升 ORDER BY的速度
