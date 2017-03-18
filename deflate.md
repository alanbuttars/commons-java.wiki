See [https://en.wikipedia.org/wiki/DEFLATE](https://en.wikipedia.org/wiki/DEFLATE).

### Compression ###
```java
File source = new File("test.txt");
File destination = new File("test.txt.deflate");
Compress.file(source).withDeflate().to(destination);

Compress.file(source).withDeflate()//
  .andParameters(new DeflateParameters())//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.deflate");
File destination = new File("test.txt");
Decompress.compressedFile(source).withDeflate().to(destination);

Decompress.compressedFile(source).withDeflate()//
  .andParameters(new DeflateParameters())//
  .to(destination);
```