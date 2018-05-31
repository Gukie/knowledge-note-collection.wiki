## 查询 log-info.log中 有'##hello world'字符串信息的 行，并且只输出最后的3条

```
grep --color '##hello world' log-info.log | tail -3 | grep --color '##hello world'
```