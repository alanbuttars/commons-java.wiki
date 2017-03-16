Compression not supported

```java
/* Decompression */
File source = new File("test.arj");
File destination = new File("test");
Decompress.archive(source).withArj().to(destination);

Decompress.archive(source).withArj().andEncoding("UTF16").to(destination);
```