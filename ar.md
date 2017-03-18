See [https://en.wikipedia.org/wiki/Ar_(Unix)](https://en.wikipedia.org/wiki/Ar_(Unix)).

### Compression ###
```java
File source = new File("test");
File destination = new File("test.a");
Compress.directory(source).withAr().to(destination);

Compress.directory(source).withAr()//
  .andGroupId(0)//
  .andUserId(0)//
  .andLongFileMode(ArArchiveOutputStream.LONGFILE_ERROR)//
  .andMode(33188)//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.a");
File destination = new File("test");
Decompress.archive(source).withAr().to(destination);
```