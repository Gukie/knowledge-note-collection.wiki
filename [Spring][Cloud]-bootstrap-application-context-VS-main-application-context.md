## refer
- http://cloud.spring.io/spring-cloud-static/Finchley.M6/multi/multi__spring_cloud_context_application_context_services.html#_the_bootstrap_application_context

## bootstrap application context VS main(local) application context

Spring cloud会有两个 application context
- bootstrap application context
 > - 是main application context的 parent
 > - bootstrap application context的配置项, 默认是不能被local(main)的配置项 override
 > - bootstrap application context的配置文件名为: boostrap.yml/boostrap.properties

- main application context
 > - 配置文件为： application.yml/application.properties

---
### Note:
bootstrap application 可以通过以下参数将其禁用掉：
```
spring.cloud.bootstrap.enabled=false
```

原文如下：
>You can disable the bootstrap process completely by setting spring.cloud.bootstrap.enabled=false (e.g. in System properties).
