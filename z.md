### Compression ###
Not supported.

### Decompression ###
```java
File source = new File("test.txt.z");
File destination = new File("test.txt");
Decompress.compressedFile(source).withZ().to(destination);
```