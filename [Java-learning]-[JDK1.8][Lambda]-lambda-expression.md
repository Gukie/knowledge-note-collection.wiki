## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#use-case


## 1. Lambda 表达式

Lambda表达式，可以用来替换一个隐式的接口实现，前提是：该接口只有一个方法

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
