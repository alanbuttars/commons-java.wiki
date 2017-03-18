See [https://en.wikipedia.org/wiki/Cpio](https://en.wikipedia.org/wiki/Cpio).

### Compression ###
```java
File source = new File("test");
File destination = new File("test.cpio");
Compress.directory(source).withCpio().to(destination);

Compress.directory(source).withCpio()//
  .andBlockSize(CpioConstants.BLOCK_SIZE)//
  .andEncoding(CharsetNames.UTF_16)//
  .andFormat(CpioConstants.FORMAT_NEW_CRC)//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.cpio");
File destination = new File("test.txt");
Decompress.archive(source).withCpio().to(destination);

Decompress.archive(source).withCpio()//
  .andBlockSize(CpioConstants.BLOCK_SIZE)//
  .andEncoding(CharsetNames.UTF_16)//
  .to(destination);
```