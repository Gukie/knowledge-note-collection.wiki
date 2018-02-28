

Spring中可以创建同一class类型的Bean多个，使用的时候可以自己配置是哪个. 由于有多个bean，所以需要选定其中一个bean为default的，可以通过@Primary

```
@Configuration
public class MyConfiguration {

    @LoadBalanced
    @Bean
    RestTemplate loadBalanced() {
        return new RestTemplate();
    }

    @Primary
    @Bean
    RestTemplate restTemplate() {
        return new RestTemplate();
    }
}

public class MyClass {
    @Autowired // use the default one.
    private RestTemplate restTemplate;

    @Autowired
    @LoadBalanced // use the loadBalanced one
    private RestTemplate loadBalanced;

    public String doOtherStuff() {
        return loadBalanced.getForObject("http://stores/stores", String.class);
    }

    public String doStuff() {
        return restTemplate.getForObject("http://example.com", String.class);
    }
}
```