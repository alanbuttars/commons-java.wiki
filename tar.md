See [https://en.wikipedia.org/wiki/Tar_(computing)](https://en.wikipedia.org/wiki/Tar_(computing)).

### Compression ###
```java
File source = new File("test");
File destination = new File("test.tar");
Compress.directory(source).withTar().to(destination);

Compress.directory(source).withTar()//
  .andAddPaxHeadersForNonAsciiNames(true)//
  .andBigNumberMode(TarArchiveOutputStream.BIGNUMBER_ERROR)//
  .andBlockSize(TarConstants.DEFAULT_BLKSIZE)//
  .andEncoding("UTF8")//
  .andLongFileMode(TarArchiveOutputStream.LONGFILE_ERROR)//
  .andPreserveLeadingSlashes(true)//
  .andRecordSize(TarConstants.DEFAULT_RCDSIZE)//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.tar");
File destination = new File("test");
Decompress.archive(source).withTar()//
  .andBlockSize(TarConstants.DEFAULT_BLKSIZE)//
  .andEncoding("UTF8")//
  .andRecordSize(TarConstants.DEFAULT_RCDSIZE)//
  .to(destination);
```