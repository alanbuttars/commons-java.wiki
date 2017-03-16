### Compression ###
Not supported.

### Decompression ###
Standard snappy:
```java
File source = new File("test.txt.sz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withSnappy().to(destination);

Decompress.compressedFile(source).withSnappy()//
  .andBlockSize(SnappyCompressorInputStream.DEFAULT_BLOCK_SIZE)//
  .to(destination);
```

Framed snappy:
```java
FramedSnappyDialect dialect = FramedSnappyDialect.IWORK_ARCHIVE;
Decompress.compressedFile(source).withFramedSnappy()//
  .andDialect(FramedSnappyDialect.IWORK_ARCHIVE)//
  .to(destination);
```