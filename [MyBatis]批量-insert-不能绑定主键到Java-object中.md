## refer
- http://blog.csdn.net/jiangeeq/article/details/55047116

## issue description

DAO:
```
	/**
	 * 批量新增
	 * @param itemList
	 * @return
	 */
	int batchInsert(@Param("itemList") List<TopologyDO> itemList);
```

DAO.xml:
```
<insert id="batchInsert" useGeneratedKeys="true" keyProperty="id" keyColumn="id" >
   	INSERT INTO topology(
        	<include refid="Base_Column_List"></include>
        )VALUES
        	<foreach collection="itemList" separator="," item="item">
        		(
        			#{item.id}
                             ...
                         )
                </foreach>
</insert>
```

会报以下错误:
```
org.apache.ibatis.exceptions.PersistenceException: 
### Error updating database.  Cause: org.apache.ibatis.executor.ExecutorException: Error getting generated key or setting result to parameter object. Cause: org.apache.ibatis.binding.BindingException: Parameter 'id' not found. Available parameters are [itemList, param1]
### The error may involve defaultParameterMap
### The error occurred while setting parameters
```
## 解决
Google了一把之后，发现批量新增的时候绑定ID，是 **Mybatis 3.3.1**之后支持的. 具体解决如下：
- 升级Mybatis版本到3.3.1。官方在这个版本中加入了批量新增返回主键id的功能
- 在Dao中不能使用@param注解
- DAO.xml中foreach的collection的值必须为 "list"

DAO.java:
```
int batchInsert(List<TopologyDO> itemList);
```

DAO.xml:
```
<insert id="batchInsert" useGeneratedKeys="true" keyProperty="id" keyColumn="id" >
   	INSERT INTO topology(
        	<include refid="Base_Column_List"></include>
        )VALUES
        	<foreach collection="list" separator="," item="item">
        		(
        			#{item.id}
                             ...
                         )
                </foreach>
</insert>
```
