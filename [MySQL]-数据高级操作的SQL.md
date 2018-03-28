## refer
- https://blog.csdn.net/qq_33349750/article/details/56680555

## 高级SQL

- 创建表
>- Create table 表名 like 被复制表名
>- Insert into 表名（字段列表）select 字段列表/* from 数据表名;

- 删除数据, delete from vs truncate
>- delete from
>>-- 主要是删除数据，不删除表结构. 
>>-- 删除之后，再插入数据，如果主键是自增的，还是会从之前删除的最大值开始自增

>- truncate
>> 会先删除table，包括表结构. 然后再创建


- 查询

>- 多表查询
>>从一张表中取出一条记录，去另外一张表中匹配所有记录，而且全部保留：（记录数和字段数），我们将这种结果称为笛卡儿积（交叉连接），然而笛卡儿积没什么用，所以应该尽量避免

>- where语句 vs Having 语句
>>- where是直接 在从磁盘读取数据的时候就进行判断的语句. 过滤出来的结果会被加载到内存中. 所以不能用字段的别名进行判断
>>- having 用在 group by 场景中，是直接在内存中进行操作的，可以使用字段的别名