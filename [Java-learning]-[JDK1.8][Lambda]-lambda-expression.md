## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#use-case


## 1. Lambda 表达式

Lambda表达式，可以用来替换一个隐式的接口实现，前提是：该接口只有一个抽象方法. (之所以这么说，是因为java8开始，接口也可以实现方法了，只有一个抽象方法的接口，也叫 **functional interface**)

比如 Java8中，经常会用到的 Function 接口，它就只有好几个已经实现了的方法，但只又一个抽象方法，所以可以用 lambda表达式来替代它的实现.


```
@FunctionalInterface
public interface Function<T, R> {
   
    R apply(T t);
   
    default <V> Function<V, R> compose(Function<? super V, ? extends T> before) {
        Objects.requireNonNull(before);
        return (V v) -> apply(before.apply(v));
    }
    
    default <V> Function<T, V> andThen(Function<? super R, ? extends V> after) {
        Objects.requireNonNull(after);
        return (T t) -> after.apply(apply(t));
    }
    
    static <T> Function<T, T> identity() {
        return t -> t;
    }
}

```

### Lambda表达式，code example
```
public class RosterTest {
...
 interface CheckPerson {
        boolean test(Person p);
    }

...
public static void printPersons(
        List<Person> roster, CheckPerson tester) {
        for (Person p : roster) {
            if (tester.test(p)) {
                p.printPerson();
            }
        }
    }
...
}
```
调用的时候，可以这么写：
```
List<Person> roster = new ArrayList<>();
RosterTest.printPersons(roster,p->p.getAge()>10 && p.getAge()<30);
```
其中
>
p->p.getAge()>10 && p.getAge()<30

- **->** 左边的是参数，多个用逗号分隔
- **->** 右边的是实现，表示方法的实现
