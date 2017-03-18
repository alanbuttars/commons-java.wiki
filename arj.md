See [https://en.wikipedia.org/wiki/ARJ](https://en.wikipedia.org/wiki/ARJ).

### Compression ###
Not supported.

### Decompression ###
```java
File source = new File("test.arj");
File destination = new File("test");
Decompress.archive(source).withArj().to(destination);

Decompress.archive(source).withArj().andEncoding("UTF16").to(destination);
```