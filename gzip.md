See [https://en.wikipedia.org/wiki/Gzip](https://en.wikipedia.org/wiki/Gzip).

### Compression ###
```java
File source = new File("test.txt");
File destination = new File("test.txt.gz");
Compress.file(source).withGzip().to(destination);

Compress.file(source).withGzip()//
  .andParameters(new GzipParameters())//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.gz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withGzip().to(destination);

Decompress.compressedFile(source).withGzip()//
  .andDecompressConcatenated(true)//
  .to(destination);
```