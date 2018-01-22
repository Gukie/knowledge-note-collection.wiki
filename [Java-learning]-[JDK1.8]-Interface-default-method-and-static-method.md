## refer
- https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html

## outline
Since Java8, 在interface中可以定义
- default method. 该方法会有一个 default关键字，任何继承它的，可以选择重写，也可以选择使用默认的
- static method. 这种方法，就是一个 静态的方法，属于interface，不属于interface的实现类. 可以使用它替代 util等工具类. 这样就可以每个interface都有自己的工具方法了。

## code
```
public interface TestInterface {

	default int getNumber(){
	
		return 100;
	}
	
	static int hello(){
		return 10000;
	}
	
	int setNumber();
}
```