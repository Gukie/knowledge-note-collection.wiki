## refer
- https://blog9go.com/myweishanli/article/540


## Where语句中的 列顺序
**能过滤掉越多数据的列，放在where语句的越靠末尾的位置上**


WHERE子句后面的条件顺序对大数据量表的查询会产生直接的影响，如：
```
Select * from zl_yhjbqk where dy_dj = '1KV以下' and xh_bz=1
Select * from zl_yhjbqk where xh_bz=1  and dy_dj = '1KV以下'
```
以上两个SQL中dy_dj（电压等级）及xh_bz（销户标志）两个字段都没进行索引.所以执行的时候都是全表扫描；
>第一条SQL的dy_dj = '1KV以下'条件在记录集内比率为99%，而xh_bz=1的比率只为0.5%，在进行第一条SQL的时候99%条记录都进行dy_dj及xh_bz的比较，而在进行第二条SQL的时候0.5%条记录都进行dy_dj及xh_bz的比较，以此可以得出第二条SQL的CPU占用率明显比第一条低。
表之间的连接必须写在其他WHERE条件之前, 那些可以过滤掉最大数量记录的条件必须写在WHERE子句的末尾. [越有效地缩小范围的条件越放后]