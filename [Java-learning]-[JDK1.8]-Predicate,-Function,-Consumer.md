## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#use-case

## Predicate, Function, Consumer
- Predicate: 条件判断.相当于一个过滤的操作，得出的结果会输出给Function
- Function: 执行的方法.
- Consumer: 最后对Function执行的结果，进行一些操作

```
public class RosterTest {
...
public static <X, Y> void processElements(
        Iterable<X> source,
        Predicate<X> tester,
        Function<X, Y> mapper,
        Consumer<Y> block) {
            for (X p : source) {
                if (tester.test(p)) {
                    Y data = mapper.apply(p);
                    block.accept(data);
                }
            }
    }

...
}
```
调用的方式：
```
processElements(
            roster,
            p -> p.getGender() == Person.Sex.MALE
                && p.getAge() >= 18
                && p.getAge() <= 25,
            p -> p.getEmailAddress(),
            email -> System.out.println(email)
        );
```