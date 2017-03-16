### Compression ###
```java
File source = new File("test.txt");
File destination = new File("test.txt.lzma");
Compress.file(source).withLzma().to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.lzma");
File destination = new File("test.txt");
Decompress.compressedFile(source).withLzma().to(destination);
```