## refer:
- https://stackoverflow.com/questions/5256599/what-are-file-descriptors-explained-in-simple-terms
- https://en.wikipedia.org/wiki/File_descriptor

## File Descriptor 是什么

- File descriptor存在于Kernel中
- File Descriptor 是操作系统中，用于访问文件或者输入/输出资源的时所需用到的 指示器/句柄
>a file descriptor (FD, less frequently fildes) is an abstract indicator (handle) used to access a file or other input/output resource, such as a pipe or network socket.

- OS每次打开一个文件或者一个资源，都会创建一个Entry，然后这个Entry会存在于一个table中. 该table就是 File Descriptor table. entry会有一个从0开始计数的数值表示该entry，然后该Entry number会存到 file descriptor table中