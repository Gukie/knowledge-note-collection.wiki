## refer
- [一篇文章了解RPC框架原理](https://mp.weixin.qq.com/s?__biz=MzUxNDA1NDI3OA==&mid=2247484514&idx=1&sn=e9017c1658002471057e08676ee98d9a&chksm=f94a858bce3d0c9dfd3014cec7af264c1142f20e655621f74f404d05a69cafa61780cd174840&mpshare=1&scene=1&srcid=070988HiZLQYvIlfp4Z6jHZw&pass_ticket=9%2BuER7ZjEc22XC3Qb%2Fww0YWHUs9yccNfTv7Dyl0e8Q9iFbC%2FAoxI796SyE6MMqIQ#rd )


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
>> - 将方法的执行结果包装，然后序列化，传输回 client端.


- 整体流程图如下
![](https://mmbiz.qpic.cn/mmbiz_png/YUYc62VIvE1SKWStSLRPtegHXzUgh7nxiazQq4HiaIhPtiakFI55tGymeTLz5382aICHDKzNhuLkAjiaC7WK9UnHVA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

