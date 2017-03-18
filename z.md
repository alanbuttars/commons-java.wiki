See [https://en.wikipedia.org/wiki/Compress](https://en.wikipedia.org/wiki/Compress).

### Compression ###
Not supported.

### Decompression ###
```java
File source = new File("test.txt.z");
File destination = new File("test.txt");
Decompress.compressedFile(source).withZ().to(destination);
```