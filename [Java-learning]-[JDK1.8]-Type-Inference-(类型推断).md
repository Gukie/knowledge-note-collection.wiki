## refer
- https://docs.oracle.com/javase/tutorial/java/generics/genTypeInference.html
- https://docs.oracle.com/javase/8/docs/technotes/guides/language/enhancements.html#javase8

## outline
- Java8 对Type reference，进行了增强，在使用的时候，可以忽略类型. 尤其是对于泛型的使用的时候

```
static <T> List<T> emptyList();
void processStringList(List<String> stringList) {
    // process stringList
}
```
before Java8 
```
List<String> stringList = new ArrayList<>();
stringList.add("A");
stringList.addAll(Arrays.<String>asList());

processStringList(Collections.<String>emptyList());
```
Since Java8 
```
List<String> stringList = new ArrayList<>();
stringList.add("A");
stringList.addAll(Arrays.asList());

processStringList(Collections.emptyList());
```
