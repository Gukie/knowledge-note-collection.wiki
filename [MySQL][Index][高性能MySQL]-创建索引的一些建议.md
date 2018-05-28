## refer
《高性能MySQL》 - Page183  to Page187

## tips
- 对于选择性不高，但是查询时频繁使用到的字段，可以将它们作为索引的前缀. 提高查询效率. 如果SQL中没有用到该字段，可以考虑通过IN的方式，将他们的值都列举进来
>比如 sex,country 这种字段，他们在查询的时候，会被频繁用到。但选择性地

- 一个SQL中遇到第一个范围索引，后面用到的索引，就将会被忽略. 所以应该尽量将范围搜索放到WHERE语句比价靠后的位置，或者换成其他方式，比如IN
- 由于 范围搜索后面的索引会被忽略，所以，如果可以用 IN 替换 BETWEEN AND，就用IN来替换
- 对于ORDER BY中的字段，也需要将其纳入到索引中去. 如果在有索引的情况下，查询的速度仍然很慢，可以考虑延迟关联

>比如，假设已经有索引 <sex,rating>了，但以下SQL，仍然会很慢，因为ORDER BY 和LIMIT偏移量的组合已经翻到很后面了
```
SELECT * FROM profiles where sex='M' ORDER BY rating LIMIT 100000,10
```
>可以采用缓存的方式解决以上问题. 但SQL的化，可以采用延迟关联的方式：
>1. 先将 primary key 捞出来
>2. 然后再获取想要获取的数据

```
SELECT * FROM profiles INNER JOIN (
 SELECT id FROM profiles where sex = 'M' ORDER BY rating LIMIT 100000,10
) AS x USING id
```