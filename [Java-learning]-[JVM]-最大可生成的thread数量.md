## refer
- http://jzhihui.iteye.com/blog/1271122
- https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html#Thread-java.lang.ThreadGroup-java.lang.Runnable-java.lang.String-long-



## thread stack size

在Thread的构造函数中，对于 thread stack size，有详细的介绍
- 当 stack size变大的时候，当前线程就可以 容纳下 depth 更大的递归链
- 当 stack size变小的时候，JVM就可以创建更多的线程出来，以处理task
- 当 stack size被设置的过大的时候，JVM会将stack size设置成一个 根据平台自身条件计算出来的最合适的最大值
- 当 stack size被设置的过小的时候，JVM会将stack size设置成一个 根据平台自身条件计算出来的最合适的最小值

原文:
>
This constructor is identical to Thread(ThreadGroup, Runnable, String) with the exception of the fact that it allows the thread stack size to be specified. The stack size is the approximate number of bytes of address space that the virtual machine is to allocate for this thread's stack. The effect of the stackSize parameter, if any, is highly platform dependent. 

On some platforms, specifying a higher value for the stackSize parameter may allow a thread to achieve greater recursion depth before throwing a StackOverflowError. Similarly, specifying a lower value may allow a greater number of threads to exist concurrently without throwing an OutOfMemoryError (or other internal error). The details of the relationship between the value of the stackSize parameter and the maximum recursion depth and concurrency level are platform-dependent. On some platforms, the value of the stackSize parameter may have no effect whatsoever. 

The virtual machine is free to treat the stackSize parameter as a suggestion. If the specified value is unreasonably low for the platform, the virtual machine may instead use some platform-specific minimum value; if the specified value is unreasonably high, the virtual machine may instead use some platform-specific maximum. Likewise, the virtual machine is free to round the specified value up or down as it sees fit (or to ignore it completely). 


