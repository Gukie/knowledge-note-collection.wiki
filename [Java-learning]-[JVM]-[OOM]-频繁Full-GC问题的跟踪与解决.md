## refer
- http://www.importnew.com/23761.html (JVM命令调优)

## 问题描述
系统内存占用率很高，频繁进行了Full GC. 致使发送了很多的报警

## 解决的步骤
- dump heap file
- 用MAT 进行分析
- 找到占用大的类，进行分析
- 寻找可能的解决方案，并进行尝试. 直到问题解决

## 1. Dump heap file
将系统的 堆内存的镜像文件 dump下来，方便分析
- 找到对应的java应用程序，可用 
>- top
>- netstat -nptl | grep <port>
>- ps -aux |grep java
>- jps -l -m

## 2. 下载并使用 Memory Analyzer Tool 进行分析
在这次遇到的中，发现有一个很大的hashmap，里面有好多的node.
key: org/apache/ibatis/javassist/bytecode/SignatureAttribute$TypeParameter
value: org.apache.tomcat.util.bcel.classfile.Unknown
该文件里面，有一个byte数组，占用了很大的内存

HashMap的每一个node都这样，就会形成一个很恐怖的 内存占用量.这就可以怀疑是mybatis有问题了.

## 解决
直接在Google中搜索： 
org/apache/ibatis/javassist/bytecode/SignatureAttribute$TypeParameter

发现有一些同行遇到了该问题，然后去了解，发现是mybatis版本的问题
当时我们用的 mybatis版本是 3.3.1， 我们升级到 3.4.2之后

再部署，使用以下命令，发现就不会了
