## refer
《高性能MySQL》 P175-P187

## 索引在ORDER BY中的使用

首先需要注意的是
>- 如果索引不能完全覆盖查询所需的所有列时，MySQL会在每扫描一条索引记录的时候，就会回表查询一次对应的行.这基本上是随机IO，所以按索引顺序读取数据的速度通常比顺序的全表扫描慢. (如果使用索引排序之后，查询依然很慢的化，通常可以使用覆盖索引进行延迟关联，进行优化. 详见P187)

能使用到索引进行排序的情况：
1. ORDER BY中的字段完全匹配某个索引的时候，会用到对应的索引进行排序.
2. 多表关联的查询时，只有第一个表可以使用到索引，其他表不行
3. 对于第一种情况，也有特殊的，就是Where条件中包含的列，跟ORDER BY中的列，正好组合成索引的所有列，并且where中的列，是一个常量
4. ORDER BY中包含的所有的字段的排序顺序，需要是统一的，要么是正序(ASC), 要么是倒序(DESC),不能某个字段是ASC，某个字段是DESC
5. ORDER BY中的字段，不能使用不在 索引中的字段

比如，一个索引的列是：<c1,c2,c3>
那么：
```
... WHERE c1='' ORDER By c2,c3
```
```
... WHERE c4='' and c1='' ORDER By c2,c3; - 虽然有c4的存在，但<c1,c2,c3> 刚好组成index中的字段
```

以下不会使用 索引进行排序
```
... WHERE c1>'' ORDER By c2,c3 - c1使用了范围查询
```
```
... WHERE c1 IN('A','B') ORDER By c2,c3 - 因为：对于排序来说，IN 是一个范围查询
```
```
... WHERE c1='' ORDER By c2 DESC ,c3 ASC - 因为：倒序跟正序不能同时存在
```
```
... WHERE c1 ORDER By c2,c4 - 因为：ORDER BY 中使用了c4，c4不在索引的字段里面 
```

---

```
CREATE TABLE `building` (
	`id` VARCHAR(32) NOT NULL,
	`name` VARCHAR(128) NULL DEFAULT NULL,
	`location` VARCHAR(256) NULL DEFAULT NULL,
	`avg_price_txt` VARCHAR(16) NULL DEFAULT NULL,
	`avg_price` DECIMAL(10,0) NULL DEFAULT NULL,
	`plate` VARCHAR(32) NULL DEFAULT NULL,
	`total_price` VARCHAR(32) NULL DEFAULT NULL,
	`gmt_created` DATETIME NULL DEFAULT NULL,
	`gmt_modified` DATETIME NULL DEFAULT NULL,
	`source` VARCHAR(32) NULL DEFAULT NULL,
	`test_char` CHAR(10) NULL DEFAULT NULL,
	PRIMARY KEY (`id`),
	INDEX `name_index` (`name`),
	INDEX `test_char_index` (`test_char`),
	INDEX `composit_plate_avg_price_index` (`plate`, `avg_price`),
	INDEX `idx_name_price_order_by` (`name`, `avg_price`, `source`)
)
```
explain
select * from building order by name, avg_price,source;
```
使用的是 filesort，原因是索引的列没有全部包含 select中的列，每一次读取索引的数据都需要回表查询一次.
---
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | ALL | (NULL) | (NULL) | (NULL) | (NULL) | 1800 | 100.00 | Using filesort | 


```
EXPLAIN SELECT id FROM building ORDER BY name, avg_price,source;
```
因为索引的列全部了包含 select中的列，就使用 index进行索引
---
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | index | (NULL) | idx_name_price_order_by | 492 | (NULL) | 1800 | 100.00 | Using index | 
