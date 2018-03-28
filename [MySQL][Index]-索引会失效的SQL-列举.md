## refer
- https://segmentfault.com/a/1190000006063289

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

以下两个SQL语句的 执行计划是一样的，因为 1=0 会被忽略掉
```
explain
select * from building where 1=0 OR (avg_price between 1 and 90000 )limit 10;
```
```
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


