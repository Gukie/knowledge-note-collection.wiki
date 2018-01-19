## refer
- https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html

## Code Example



```
public class Person {

    public enum Sex {
        MALE, FEMALE
    }

    String name;
    LocalDate birthday;
    Sex gender;
    String emailAddress;

    public int getAge() {
        // ...
    }
    
    public Calendar getBirthday() {
        return birthday;
    }    

    public static int compareByAge(Person a, Person b) {
        return a.birthday.compareTo(b.birthday);
    }}



Person[] rosterAsArray = roster.toArray(new Person[roster.size()]);
class PersonAgeComparator implements Comparator<Person> {
    public int compare(Person a, Person b) {
        return a.getBirthday().compareTo(b.getBirthday());
    }
}
        
Arrays.sort(rosterAsArray, new PersonAgeComparator());
```

用Java 8 的 method reference写的化，就是下：
```
Arrays.sort(rosterAsArray, Person::compareByAge);

```
## 几种类型

种类 | 示例
------------ | -------------
Reference to a static method													|ContainingClass::staticMethodName
Reference to an instance method of a particular object							|containingObject::instanceMethodName
Reference to an instance method of an arbitrary object of a particular type	|ContainingType::methodName
Reference to a constructor														|ClassName::new
