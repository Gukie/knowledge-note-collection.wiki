## refer
- http://outofmemory.cn/java/io-stream-resource-leak-analysis

## NOTE
-  InputStream/Outputstream close()方法，**does nothing**
```
public void close() throws IOException {
    }
```


- InputStream/Outputstream 的**子类，在调用close方法的时候，**会释放资源**

FileInputStream的close方法
```
 public void close() throws IOException {
        synchronized (closeLock) {
            if (closed) {
                return;
            }
            closed = true;
        }
        if (channel != null) {
           channel.close();
        }

        fd.closeAll(new Closeable() {
            public void close() throws IOException {
               close0();
           }
        });
    }
```

- InputStream/Outputstream 的**子类，在GC的时候，会被释放资源. 因为他们的finalize()方法会去释放资源**

FileInputStream::finalize()
```
 protected void finalize() throws IOException {
        if ((fd != null) &&  (fd != FileDescriptor.in)) {
            /* if fd is shared, the references in FileDescriptor
             * will ensure that finalizer is only called when
             * safe to do so. All references using the fd have
             * become unreachable. We can call close()
             */
            close();
        }
    }
```