
The annotaion **@Rollback** should be used along with **@Transactional**

Otherwise, it will not work.

```
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations={"classpath:spring/spring-mybatis.xml"})
@Rollback
@Transactional
public class BaseMapperTest {

}
```