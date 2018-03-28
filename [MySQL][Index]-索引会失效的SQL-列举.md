## refer
- https://segmentfault.com/a/1190000006063289

## 哪些情况下的SQL会不使用索引
- SQL中包含 数学计算/函数运算
- SQL中使用了 OR 关键字
- SQL中的like不是后缀，即不是 'xxx%' 而是 '%xxx'


### SQL中使用了 OR的SQL，索引使用情况

- 大部分情况，使用了OR，索引都会被失效
比如有一个table表，建立了一个索引: avg_price_index
```
-- avg_price_index 索引会被忽略掉， 会进行全表扫描
explain
select * from building where location='122' OR (avg_price between 1 and 90000 )limit 10;
```
执行计划如下，可以看出 "type": "ALL"，即是一个全表扫描，所以索引就失效了
```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "ALL",
			"possible_keys": "avg_price_index",
			"key": null,
			"key_len": null,
			"ref": null,
			"rows": 1785,
			"filtered": 20.00,
			"Extra": "Using where"
		}
	]
}
```
- 如果其中一个 条件计算出来的结果，明显是false， 索引还是会被使用
以下两个SQL语句的 执行计划是一样的，因为 1=0 会被忽略掉
```
-- 以下两个SQL等价，因为 1=0 会被忽略掉
explain
select * from building where 1=0 OR (avg_price between 1 and 90000 )limit 10;

explain
select * from building where (avg_price between 1 and 90000 )limit 10;
```

执行计划如下:
```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "range",
			"possible_keys": "avg_price_index",
			"key": "avg_price_index",
			"key_len": "6",
			"ref": null,
			"rows": 580,
			"filtered": 100.00,
			"Extra": "Using index condition"
		}
	]
}
```

### 多个索引 vs 一个组合索引
- 只有两个索引的时候 plate_index， avg_price_index

```
-- 两个索引都会被用到，即 plate_index， avg_price_index
explain
select * from building where plate='122' OR (avg_price between 1 and 90000 )limit 10;
```
```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "index_merge",
			"possible_keys": "avg_price_index,plate_index",
			"key": "plate_index,avg_price_index",
			"key_len": "99,6",
			"ref": null,
			"rows": 581,
			"filtered": 100.00,
			"Extra": "Using sort_union(plate_index,avg_price_index); Using where"
		}
	]
}
```
```
-- 只会使用的一个索引，即 plate_index, avg_price_index会别忽略. 因为多个索引，只会用到一个
explain
select * from building where plate='122' AND (avg_price between 1 and 90000 )limit 10;
```
```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "ref",
			"possible_keys": "avg_price_index,plate_index",
			"key": "plate_index",
			"key_len": "99",
			"ref": "const",
			"rows": 1,
			"filtered": 32.22,
			"Extra": "Using where"
		}
	]
}
```


- 创建了组合索引 composit_plate_avg_price_index

当 plate_index, avg_price_index 跟 composit_plate_avg_price_index 同时存在的时候，会优先使用单列索引
因为 组合索引，其实一个多个列索引的组合，比如 composit_plate_avg_price_index 是以下两个索引的组合：
<plate_index>
<plate_index, avg_price_index>

```
-- 会使用 组合索引 plate_index
explain
select * from building where plate='122' AND (avg_price between 1 and 90000 )limit 10;
```

```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "ref",
			"possible_keys": "avg_price_index,plate_index,composit_plate_avg_price_index",
			"key": "plate_index",
			"key_len": "99",
			"ref": "const",
			"rows": 1,
			"filtered": 32.22,
			"Extra": "Using where"
		}
	]
}
```

如果只有一个 composit_plate_avg_price_index 
会使用 composit_plate_avg_price_index
而且 filtered= 100
```
{
	"table": "未知表",
	"rows":
	[
		{
			"id": 1,
			"select_type": "SIMPLE",
			"table": "building",
			"partitions": null,
			"type": "ref",
			"possible_keys": "composit_plate_avg_price_index",
			"key": "composit_plate_avg_price_index",
			"key_len": "105",
			"ref": "const,const",
			"rows": 1,
			"filtered": 100.00,
			"Extra": null
		}
	]
}
```

#### 组合索引是里面的组合列的一个证据
SQL如下
```
-- 会使用到 composit_plate_avg_price_index, ref 有两个 const
explain
select * from building where plate='122' AND avg_price =3000 limit 10;

-- 会使用到 composit_plate_avg_price_index。 key_len 会短一点， ref只有一个 const
explain
select * from building where plate='122'  limit 10;

-- 不符合 composit_plate_avg_price_index的顺序，会选表扫描
explain
select * from building where avg_price =3000 limit 10;
```

执行计划依次如下：
NO.1
---
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | ref | composit_plate_avg_price_index | composit_plate_avg_price_index | 105 | const,const | 1 | 100.00 | (NULL) | 

NO.2
---
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | ref | composit_plate_avg_price_index | composit_plate_avg_price_index | 99 | const | 1 | 100.00 | (NULL) | 

No.3
---
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref | rows | filtered | Extra | 
| -: | - | - | - | - | - | - | - | - | -: | -: | - | 
| 1 | SIMPLE | building | (NULL) | ALL | (NULL) | (NULL) | (NULL) | (NULL) | 1800 | 10.00 | Using where | 



