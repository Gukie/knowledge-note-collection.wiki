##
如果要将查询的字段也组合到索引中，查询的字段需出现在where字段的后面

```
EXPLAIN 
SELECT topo_id  FROM topo_entity 
where template_id in (492) and is_delete = 0;
```

以上index的字段顺序： <template_id,is_delete,topo_id>