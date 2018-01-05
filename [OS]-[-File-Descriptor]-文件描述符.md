## refer:
- https://stackoverflow.com/questions/5256599/what-are-file-descriptors-explained-in-simple-terms
- https://en.wikipedia.org/wiki/File_descriptor

一般的，每个系统都有一个 File descriptor的限制，该限制其实可以理解为是最大可访问资源的数量。所以，不能无限制的访问一个系统的资源，即不能无限制的创建 socket

## File Descriptor 是什么

- File descriptor存在于Kernel中
- File Descriptor 是操作系统中，用于访问文件或者输入/输出资源的时所需用到的 指示器/句柄
>a file descriptor (FD, less frequently fildes) is an abstract indicator (handle) used to access a file or other input/output resource, such as a pipe or network socket.

- OS每次打开一个文件或者一个资源，都会创建一个Entry，然后这个Entry会存在于一个table中. 该table就是 File Descriptor table. entry会有一个从0开始计数的数值表示该entry，然后该Entry number会存到 file descriptor table中
>In simple words, when you open a file, the operating system creates an entry to represent that file and store the information about that opened file. So if there are 100 files opened in your OS then there will be 100 entries in OS (somewhere in kernel). These entries are represented by integers like (...100, 101, 102....). This entry number is the file descriptor. So it is just an integer number that uniquely represents an opened file in operating system. If your process opens 10 files then your Process table will have 10 entries for file descriptors.

Similarly when you open a network socket, it is also represented by an integer and it is called Socket Descriptor. I hope you understand.


![](http://on-img.com/chart_image/5a4f44bce4b01acda58bb46c.png)

## File descriptor & File table & Inode table
- file descriptor table
里面是一个一个的File descriptor，值是Entry number
- file table
里面的每一项，代表当前对文件的操作模式：read，write，read-write,append等
- Inode table
该表里面存储的是具体的文件,目录或者其他的文件资源

![](https://upload.wikimedia.org/wikipedia/commons/f/f8/File_table_and_inode_table.svg)