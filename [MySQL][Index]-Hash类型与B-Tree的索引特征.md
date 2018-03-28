## refer
- https://dev.mysql.com/doc/refman/5.5/en/index-btree-hash.html#hash-index-characteristics
- https://segmentfault.com/a/1190000006063289

## 遵循的原则
- 建立索引的列的值，要尽量小. 这样会使索引文件更小,同时内存中也可以装载更多的索引键
- 字段过长，可以采用 前缀索引，或者新建一个列，建立hash 索引
- 不要创建过多的索引，这样会影响操作数据库的速率，也会增加额外的磁盘空间消耗. 因为每次更新数据，都需要对索引进行更新
- 所以，可以使用组合索引，就用组合索引. 这样比多个单个索引的效率会高好多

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

## 以下场景需要进行优化
explain SQL，得到一个执行计划，如果extra有以下的出现，就需要做一些优化了

- Using filesort: 看到这个的时候,查询就需要优化了。MYSQL需要进行额外的步骤来发现如何对返回的行排序。它根据连接类型以及存储排序键值和匹配条件的全部行的行指针来排序全部行
- Using temporary 看到这个的时候,查询需要优化了。这里,MYSQL需要创建一个临时表来存储结果,这通常发生在对不同的列集进行ORDER BY上,而不是GROUP BY上
>type的类型
>- type: 显示连接使用了何种类型。从最好到最差的连接类型为system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL,const代表一次就命中,ALL代表扫描了全表才确定结果。一般来说,得保证查询至少达到range级别,最好能达到ref。

## 组合索引 vs (多个)单索引
假设table中有三个列： A, B, C
查询语句：
```
where A='a' and B='b' and C='c'
```

- 单列索引
只对A建立索引, 这样查询的时候，会使用到A的索引.步骤如下：
>- 使用A的索引，将 值为'a'的数据捞出来. 放到一个中间集存放起来
>- 从中间集中，排除 B值不为'b', C值不为'c'的数据. 
>- 返回数据

- 多列索引
对A,B,C都建立索引. MySQL在使用的时候，只会使用它认为最有效率的索引，然后忽略其他两个索引. 
所以这就相当于一个单索引，但在维护的时候，花费的时间与资源，比单索引更多.

- 组合索引

对<A,B,C>建立组合索引.
组合索引，会一次命中，因为查询的过程，就是一个索引命中的过程. 比单索引，多索引都快

## 多表关联查询是索引效率
```
select 
  a.name,b.name,c.name
FROM
  a join b join c
on 
  a.id = b.id and b.id = c.id
```
假设每个表的数据量，都是100.

>- 如果不使用索引，会有 100*100*100次的查询，查询次数惊人
>- 如果 a,b,c在id上都有索引，那么查询次数： 100+1+1+1. 除第一张表示全表索引(必须的,要以此关联其他表，所以第一个项为100),其余的为range(索引区间获得)
>- 所以，尽量少使用join，比较危险，效率还慢. 如果非要使用join，尽量使用 left join 进行以少连多. 因为使用join 的话,第一张表是必须的全扫描的,以少关联多就可以减少这个扫描次数

## 哪些情况下的SQL会不使用索引
- SQL中包含 数学计算/函数运算
- SQL中使用了 OR 关键字
- SQL中的like不是后缀，即不是 'xxx%' 而是 '%xxx'
- SQL中的索引列的类型是字符串，而跟它比较的是一个数字

比如有一个table表，建立了一个索引: avg_price_index
```
explain
select * from building where location='122' OR (avg_price between 1 and 90000 )limit 10;
```
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | ALL | avg_price_index | (NULL) | (NULL) | (NULL) | 1785 | 20.00 | Using where | 


```
explain
select * from building where 1=0 OR (avg_price between 1 and 90000 )limit 10;
```
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | range | avg_price_index | avg_price_index | 6 | (NULL) | 580 | 100.00 | Using index condition | 

```
explain
select * from building where (avg_price between 1 and 90000 )limit 10;
```
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | range | avg_price_index | avg_price_index | 6 | (NULL) | 580 | 100.00 | Using index condition | 

