- refer: https://stackoverflow.com/questions/16186674/mysql-syntax-not-evaluating-not-equal-to-in-presence-of-null

***

由于NULL在MySQL中，表示Unknown.
所以如果field1有可能是null的时候，在 WHERE条件中，不能直接这么写
```
WHERE filed1 <> 4
 
```

应该修改为：

```
WHERE (field1 IS NULL OR field1<>4)
```