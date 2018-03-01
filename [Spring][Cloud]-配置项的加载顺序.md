## refer
- https://docs.spring.io/spring-boot/docs/2.0.0.RC2/reference/htmlsingle/#boot-features-external-config-yaml
- https://docs.spring.io/spring-boot/docs/2.0.0.RC2/reference/htmlsingle/#boot-features-external-config-profile-specific-properties

## About profile
- Spring boot load the application.properties/yml file first
- 如果找到了 profile的配置, 就会： 
>application-{profile}.properties/yml 中的配置会覆盖 application.properties/yml 中的配置.

所以，一般的做法是这样的：
- application.properties/yml 中配置基本的配置，相当于父类
- application-{profile}.properties/yml 配置特定profile的配置，相当于子类


## example
比如项目中有两个配置文件，对应两个profile.
- application-local.yml
- application.yml

application-local.yml:
```
thread:
 num: 20
```
application.yml:
```
thread:
 num: 10
```

在code中用 以下方式获取
```
@Value("${thread.num}")
	private Integer threadNum;
```

会发现 在profile="local"的时候，threadNum的值为：20

## 配置项的加载顺序

配置项的加载顺序是按照以下顺序. 排在前面的，优先.（只要在前面的配置中找到了，后面的配置就会忽略）
原文如下：
>
Spring Boot uses a very particular PropertySource order that is designed to allow sensible overriding of values. Properties are considered in the following order:

Devtools global settings properties on your home directory (~/.spring-boot-devtools.properties when devtools is active).
- @TestPropertySource annotations on your tests.
- @SpringBootTest#properties annotation attribute on your tests.
- Command line arguments.
- Properties from SPRING_APPLICATION_JSON (inline JSON embedded in an environment variable or system property).
- ServletConfig init parameters.
- ServletContext init parameters.
- JNDI attributes from java:comp/env.
- Java System properties (System.getProperties()).
- OS environment variables.
- A RandomValuePropertySource that has properties only in random.*.
- Profile-specific application properties outside of your packaged jar (application-{profile}.properties and YAML variants).
- Profile-specific application properties packaged inside your jar (application-{profile}.properties and YAML variants).
- Application properties outside of your packaged jar (application.properties and YAML variants).
- Application properties packaged inside your jar (application.properties and YAML variants).
- @PropertySource annotations on your @Configuration classes.
- Default properties (specified by setting SpringApplication.setDefaultProperties).


