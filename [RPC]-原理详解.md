## refer
- [一篇文章了解RPC框架原理](https://mp.weixin.qq.com/s?__biz=MzUxNDA1NDI3OA==&mid=2247484514&idx=1&sn=e9017c1658002471057e08676ee98d9a&chksm=f94a858bce3d0c9dfd3014cec7af264c1142f20e655621f74f404d05a69cafa61780cd174840&mpshare=1&scene=1&srcid=070988HiZLQYvIlfp4Z6jHZw&pass_ticket=9%2BuER7ZjEc22XC3Qb%2Fww0YWHUs9yccNfTv7Dyl0e8Q9iFbC%2FAoxI796SyE6MMqIQ#rd )
- [HSF 一次调用过程](http://mw.alibaba-inc.com/products/hsf/_book/mw-docs/hsf-manuel-book/chapter11.html?spm=a1zco.hsf.0.0.1e1f122ekUIwc4)


## 原理
- client端跟server端，通过TCP通信
- Server端需要先启动起来, Server端可以采用 Netty进行监听

---
- client端
>>- client 只需要interface，不需要impl.
>>- client在使用interface调用具体的方法的时候，使用代理获取去调用
>>> - 代理会做：
>>> -- 将interface的名字，调用的方法的名字，参数，都序列化好. 我们称之为 Request
>>> - 从 loadbalance中获取需要调用的 机器的地址
>>> - 通过TCP的形式，将以上两步获取的数据，传输到server端，并获取server端的返回结果

- Server端
>> - server端保留真实的impl
>> - 收到请求参数之后 反序列化为 request，然后获取对应的参数
>> - 获取到参数后，从已注册到server端的 服务中，找到正真的impl，然后通过反射调用正真的方法 【keyword: 反射】
>>>
>>>```
>>>method = clazz.getMethod(request.getMethodName(),requestParamTypes);
>>>method.setAccessible(true);
>>>result = method.invoke(service, requestParmsValues)
>>>```
>> - 将方法的执行结果包装，然后序列化，传输回 client端.

---
###  HSF的一次调用流程

- 作为服务消费方，在客户端线程（比如：tomcat线程）中首先会将用户的参数也就是请求对象进行序列化，将序列化之后的内容放置到请求通信对象中，请求通信对象对应的是HSF协议，它包含诸如请求Id等多个与请求对象无关的内容。请求通信对象会提交给I/O线程，在I/O线程中完成编码，最终发送到服务提供方，此时客户端线程会等待结果返回，处于等待状态。

- 服务提供方的I/O线程接收到二进制内容，解码后生成通信请求对象并将其递交给HSF服务端线程，在HSF服务端线程完成反序列化还原成请求对象，然后发起**反射调用**，得到结果，也就是响应对象。响应对象会在HSF服务端线程中完成序列化，并放置到通信响应对象中。HSF服务端线程会将通信响应对象提交给I/O线程，在I/O线程中完成编码，最终发送回服务消费方。

- 服务消费方收到二进制内容，在I/O线程中完成解码，生成响应通信对象，并唤醒客户端线程，客户端线程会根据响应通信对象中的内容完成反序列化，最终拿到响应对象，一次远程调用结束。

---
### Server端，是如何调用对应的类的方法
可以通过 URLClassLoader 进行反射调用.

- 接口提供方
```
public class HelloServiceImpl implements  HelloService {
    @Override
    public String sayHello() {
        return "hello, from lokia!";
    }
}
```

- 调用方
```
 // Getting the jar URL which contains target class
            URL[] classLoaderUrls = new URL[]{new URL("file:///D://tmp//jar//knoledge-note-collection-1.0-SNAPSHOT.jar")};
            // Create a new URLClassLoader
            URLClassLoader urlClassLoader = new URLClassLoader(classLoaderUrls);

            // Load the target class
            Class<?> beanClass = urlClassLoader.loadClass("com.lokia.rpc.service.HelloServiceImpl");

            // Create a new instance from the loaded class
            Constructor<?> constructor = beanClass.getConstructor();
            Object beanObj = constructor.newInstance();

            // Getting a method from the loaded class and invoke it
            Method method = beanClass.getMethod("sayHello");
            Object response = method.invoke(beanObj);
            System.out.println("response:"+response);
```