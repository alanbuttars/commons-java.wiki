### Compression ###
Not supported.

### Decompression ###
```java
File source = new File("test.dump");
File destination = new File("test");
Decompress.archive(source).withDump().to(destination);

Decompress.archive(source).withDump().andEncoding("UTF16").to(destination);
```