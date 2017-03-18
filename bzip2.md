See [https://en.wikipedia.org/wiki/Bzip2](https://en.wikipedia.org/wiki/Bzip2).

### Compression ###
```java
File source = new File("test.txt");
File destination = new File("test.txt.bz2");
Compress.file(source).withBzip2().to(destination);

Compress.file(source).withBzip2()//
  .andBlockSize(BZip2Constants.MIN_BLOCKSIZE)//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.bz2");
File destination = new File("test.txt");
Decompress.compressedFile(source).withBzip2().to(destination);

Decompress.compressedFile(source).withBzip2()//
  .andDecompressConcatenated(true)//
  .to(destination);
```