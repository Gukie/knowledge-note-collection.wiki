## refer
- https://blog.csdn.net/long798266215/article/details/79975388
- https://blog.csdn.net/TianDiYiShaOu_/article/details/51206370
- https://blog.csdn.net/russ44/article/details/78975997

## 思路
在调用的时候，重新获取对象，然后重新调用

## 解决
0. 定义一个接口
1. 让内部方法调用时，需要被代理的类实现，实现上一步的接口
2. 自定义一个BeanPostProcessor，让Spring启动的时候，完成bean的初始化之后将bean自身注入到某个field中
3. 在调用需要被代理的内部方法的地方，使用 self(类中自定义的一个field)

## code impl
```
public interface CustomInnerMethodInvokeProxyAware {

	void setSelf(Object self);
}
```
```
public class MyBeanPostProcessor implements BeanPostProcessor  {

	@Override
	public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
		return bean;
	}

	@Override
	public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
		if(bean instanceof InnerMethodInvokeProxyAware){
			InnerMethodInvokeProxyAware innerMethodInvokeProxyAware = (InnerMethodInvokeProxyAware) bean;
			innerMethodInvokeProxyAware.setSelf(bean);
		}
		return bean;
	}

}
```
```
public class myClass implements CustomInnerMethodInvokeProxyAware{
     private myClass self;
     void setSelf(Object self){
      this.self = (myClass )self;
     }
     
    public void method1(){
        self.innerMethod1(); // 采用self.xxx() 的方式
     }
    public void innerMethod1(){
     }
}
```