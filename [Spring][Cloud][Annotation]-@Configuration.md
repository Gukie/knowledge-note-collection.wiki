
## @Configuration的作用
被 @Configuration 声明的class中，可以通过 @bean 声明定义多个Bean

## @Configuration的class的引入
引入方式，通常有两种：
1. xml的方式
```
<beans>
    <context:annotation-config/>
    <bean class="com.acme.AppConfig"/>
 </beans>
```

2. component scan 的方式
@Configuration，可以作为一个特殊的Bean，可以通过@ComponentScan识别到

##  @Configuration 引入其他的@Configuration的bean
由于@Configuration可以理解为一个Bean，所以 一个@Configuration可以引入其他被声明为 @Configuration的bean. 

### 直接引入class：
```
 @Configuration
 public class DatabaseConfig {

     @Bean
     public DataSource dataSource() {
         // instantiate, configure and return DataSource
     }
 }

 @Configuration
 @Import(DatabaseConfig.class)
 public class AppConfig {

     private final DatabaseConfig dataConfig;

     public AppConfig(DatabaseConfig dataConfig) {
         this.dataConfig = dataConfig;
     }

     @Bean
     public MyBean myBean() {
         // reference the dataSource() bean method
         return new MyBean(dataConfig.dataSource());
     }
 }

```

### 通过配置文件的读入
```
@Configuration
 @ImportResource("classpath:/com/acme/database-config.xml")
 public class AppConfig {

     @Inject DataSource dataSource; // from XML

     @Bean
     public MyBean myBean() {
         // inject the XML-defined dataSource bean
         return new MyBean(this.dataSource);
     }
 }
```



