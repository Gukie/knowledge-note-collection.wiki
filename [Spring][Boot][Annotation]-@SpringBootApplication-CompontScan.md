@SpringBootApplication 里面包含了 @ComponentScan 注解的
@SpringBootApplication没有指定 scanBasePackages 或者 scanBasePackageClasses，它会默认扫面自己所在的目录下的类的


比如 
```
package org.spring.boot.cloud;

import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.PropertySource;


@SpringBootApplication
@PropertySource(value = { "classpath:test.properties" })
public class ApplicationTest {

}
```
就会扫描classpath下 package名字为**"org.spring.boot.cloud"**下以及子目录的类，不管它是是在 **src/main/java** 还是 **src/test/java** 下

所以上面的code，会将下面的类(**Application**)加载进去, **Application**扫描到的类也会被引进来. 
所以 **ApplicationTest** 可以引用到 **"org.spring.boot.test"**及其子目录下的类.
```
package org.spring.boot.cloud.start;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages={"org.spring.boot.test"})
public class Application 
{
    public static void main( String[] args )
    {
       SpringApplication.run(Application.class, args);
    }
}
```

### Source code

code location:

**org.springframework.context.annotation.ComponentScanAnnotationParser.parse(AnnotationAttributes, String)**
```
Set<String> basePackages = new LinkedHashSet<String>();
		String[] basePackagesArray = componentScan.getStringArray("basePackages");
		for (String pkg : basePackagesArray) {
			String[] tokenized = StringUtils.tokenizeToStringArray(this.environment.resolvePlaceholders(pkg),
					ConfigurableApplicationContext.CONFIG_LOCATION_DELIMITERS);
			basePackages.addAll(Arrays.asList(tokenized));
		}
		for (Class<?> clazz : componentScan.getClassArray("basePackageClasses")) {
			basePackages.add(ClassUtils.getPackageName(clazz));
		}
		if (basePackages.isEmpty()) {
			basePackages.add(ClassUtils.getPackageName(declaringClass));
		}

		scanner.addExcludeFilter(new AbstractTypeHierarchyTraversingFilter(false, false) {
			@Override
			protected boolean matchClassName(String className) {
				return declaringClass.equals(className);
			}
		});
		return scanner.doScan(StringUtils.toStringArray(basePackages));
```


