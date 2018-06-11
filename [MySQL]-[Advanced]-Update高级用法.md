## refer
- https://dev.mysql.com/doc/refman/5.6/en/update.html

## update 的高级用法
- 单表的话，update的更新顺序是从左到右的
```
UPDATE t1 SET col1 = col1 + 1, col2 = col1;
```
after executing , col1 and col2 will have the same value.

- 多表的话，update的更新顺序，不能保证
- 如果想更新一个field named id ，该字段是一个顺序的数字，又有unique的约束，这时候可以使用 order by
```
UPDATE t SET id = id + 1 ORDER BY id DESC
```
