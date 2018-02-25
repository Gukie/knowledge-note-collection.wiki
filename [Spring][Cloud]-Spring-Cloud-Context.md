## refer
- http://cloud.spring.io/spring-cloud-static/Finchley.M6/multi/multi__spring_cloud_context_application_context_services.html#_the_bootstrap_application_context

## 1. bootstrap application context VS main(local) application context


Spring cloud默认会有两个 application context
- bootstrap application context
 > - 是main application context的 parent
 > - bootstrap application context的配置项, 默认是不能被local(main)的配置项 override
 > - bootstrap application context的配置文件名为: boostrap.yml/boostrap.properties

- main application context
 > - 配置文件为： application.yml/application.properties

---
### 2. Note

- 开发人员可以创建任意多的ApplicationContext, 它们都会继承自己的bootstrap application context. 相互之间不回有干扰
- 开发人员还可以通过 继承接口的形式或者通过SpringApplicationBuilder的一些方法(parent(), child() and sibling(), 建立一个继承树
- 子的 application context的property 会覆盖 父类的property
- 但是bootstrap的property，默认是不能被覆盖的，因为它的配置是在 config server中的，属于 Remote properties. 如果要覆盖，可在config server方 通过以下方式进行：
```
 spring.cloud.config.allowOverride=true
```

- bootstrap application 可以通过以下参数将其禁用掉：
> 
 ```
 spring.cloud.bootstrap.enabled=false
 ```
原文如下：
> You can disable the bootstrap process completely by setting spring.cloud.bootstrap.enabled=false (e.g. in System properties).


---
## 3. Environment change
Spring cloud支持配置在Runtime变更. 如果某个配置变更之后，希望生效，可以在用到该配置的bean上加上 @RefreshScope 注释
注意：
- 1. 如果 bean-A用到了bean-B， bean-B中加了@RefreshScope，而bean-A中没有加. 那么bean-B中的配置的变更，不会被bean-A中看到; 如果bean-A想要看到，则必须加上 @RefreshScope
- 2. 配置变更之后，不会立马生效; 会在配置被下一次调用的时候才会生效.

原文如下：
>@RefreshScope works (technically) on an @Configuration class, but it might lead to surprising behaviour: e.g. it does not mean that all the @Beans defined in that class are themselves @RefreshScope. Specifically, anything that depends on those beans cannot rely on them being updated when a refresh is initiated, unless it is itself in @RefreshScope (in which it will be rebuilt on a refresh and its dependencies re-injected, at which point they will be re-initialized from the refreshed @Configuration).
