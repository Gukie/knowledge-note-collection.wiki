## refer
- https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#aop-aspectj-programmatic (官网)-
- https://www.oschina.net/translate/comparative_analysis_between_spring_aop_and_aspectj (Spring AOP 与 AspectJ的区别)
- https://blog.csdn.net/dm_vincent/article/details/57526325 (AOP的两种实现-Spring AOP以及AspectJ)
- https://www.eclipse.org/aspectj/doc/released/devguide/ltw.html (Load-Time Weaving的解释)

## Basic
AOP： 希望将 跨对象的点连接起来形成一个面，组成一个模块化，进行统一管理
在AOP之前的OOP，都是针对某个class进行统一管理，才能实现一些模块化

## Spring AOP vs AspectJ
最大的区别是
- Spring AOP是基于代理实现的
>- JDK 动态代理 - 代理接口
>- CGLIB 代理类
>>- 只有有一个AOP的声明中，将参数 proxy-target-class设置为了"true"，其他的AOP就会被强制使用 CGLIB了
- AspectJ是基于字节码操作的，即修改了生成的class文件,所以有几个织入时间(即修改字节码的时机)
>- 编译时 (compile-time)
>- 编译后 (post-compile-time)
>- 加载时 (load-time): class文件被classloader加载到JVM中的时候

更细节的
- Spring AOP 是与 Spring IOC 容器结合使用的，只能管理Spring IOC容器中的beans. Spring IOC之外的bean，管理不了. 比如 通过new出来的
- Spring AOP是基于代理的，只有代理类才知道 advice的存在，代理类内部的target是不知道的. 所以当代理的方法还会调用内部方法时，后者是不会被代理到的
- Spring AOP是基于代理的，可以理解为基于继承，所以 private方法，final方法，static方法，property是不能被代理的; 如果要代理这些，可以考虑使用AspectJ
- Spring AOP的好大一部分是参考AspectJ，比如 @AspectJ 这种注解

## 三个常见的 AOP声明
- <aop:config>  - Spring AOP里 使用XML进行配置AOP
- <aop:aspectj-autoproxy> - Spring AOP中@AspectJ 注解的使用
- <tx:annotation-driven/> - 声明了这个，在项目中，事务注解(比如 @Transactional)就可以使用了
```
Multiple <aop:config/> sections are collapsed into a single unified auto-proxy creator at runtime, which applies the strongest proxy settings that any of the <aop:config/> sections (typically from different XML bean definition files) specified. This also applies to the <tx:annotation-driven/> and <aop:aspectj-autoproxy/> elements.

To be clear: using proxy-target-class="true" on <tx:annotation-driven/>, <aop:aspectj-autoproxy/> or <aop:config/> elements will force the use of CGLIB proxies for all three of them.
```
## others
- 对于在Spring 容器中声明过的Bean，在其class上不要再加 @Configurable注解了，否则会生成两个bean： 一个是通过Spring容器，一个是通过AspectJ生成的
- @Transactional 
>- 定义在class上，该类的所有public的方法都会被作用到
>- 定义在class上的method上时，作用到 定义的method上. 该method可以是public或者private