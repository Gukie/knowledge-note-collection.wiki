
## 1. @Configuration的作用
被 @Configuration 声明的class中，可以通过 @bean 声明定义多个Bean


## 2. @Configuration的class的引入
引入方式，通常有两种：
- xml的方式
```
<beans>
    <context:annotation-config/>
    <bean class="com.acme.AppConfig"/>
 </beans>
```

- component scan 的方式
@Configuration，可以作为一个特殊的Bean，可以通过@ComponentScan识别到

## 3. @Configuration 引入其他的@Configuration的bean
由于@Configuration可以理解为一个Bean，所以 一个@Configuration可以引入其他被声明为 @Configuration的bean. 

#### 直接引入class：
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

#### 通过配置文件的读入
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

## 4. Test
在测试的时候，可以通过以下方式，将 被声明在@Configuration的bean中的Bean加载进来
```
@ContextConfiguration(classes={AppConfig.class, DatabaseConfig.class})
```
## 5. Notice
被 @Configuration 注释的 类必须满足：
- @Configuration classes must be non-final 
- @Configuration classes must be non-local (may not be declared within a method) 
- Any nested configuration classes must be static. 
```
 @Configuration
 public class AppConfig {

     @Inject DataSource dataSource;

     @Bean
     public MyBean myBean() {
         return new MyBean(dataSource);
     }

     @Configuration
     static class DatabaseConfig {
         @Bean
         DataSource dataSource() {
             return new EmbeddedDatabaseBuilder().build();
         }
     }
 }

```

