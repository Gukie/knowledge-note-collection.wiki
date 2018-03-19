## refer
- https://help.aliyun.com/document_detail/31818.html?spm=a2c4g.11186623.6.540.fpPqjH (OSS 产品优势)
- https://help.aliyun.com/document_detail/52830.html?spm=5176.8465980.home.d2.470c1450w5sMWS (OSS功能概览)
- https://help.aliyun.com/document_detail/27135.html (URL鉴权)
- https://help.aliyun.com/document_detail/31869.html?spm=a2c4g.11186623.2.10.UUPzgM (防盗链)

## OSS 相比 自己开发的 文件系统
- OSS 采用扁平化的方式进行文件的存储，不会有目录
- 空间的回收利用
- 拥有访问日志记录功能
- 数据的安全性，容灾管理(分布式的存储)
- 可以给文件设置生命周期
- 对文件的访问，可以将自己的域名绑定到OSS外网域名，进行访问
- 可以对文件设置事件通知，一旦有改变，就可以收到通知
- 回源设置： 
>>- 当数据在OSS上不存在，会去源站里获取数据，然后写入到OSS中，返回给client
>>- 这样适合数据迁移，有些冷数据可能没有及时的迁移到OSS中，就适合该功能

- 权限管理
- 安全性
>>- 防盗链
>>>采用设置 refer白名单的方式，对请求的header中的 refer进行校验
>>- URL鉴权 
>>>采用加密的方式，对URL进行加密，然后server在收到URL的时候进行解密. 这样在传输的过程中，数据可以保证不会外泄