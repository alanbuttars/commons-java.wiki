See [https://en.wikipedia.org/wiki/Pack200](https://en.wikipedia.org/wiki/Pack200).

### Compression ###
```java
File source = new File("test.txt");
File destination = new File("test.txt.pack");
Compress.file(source).withPack200().to(destination);

Compress.file(source).withPack200()//
  .andMode(Pack200Strategy.TEMP_FILE)//
  .andProperties(new HashMap<String, String>())//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.txt.pack");
File destination = new File("test.txt");
Decompress.compressedFile(source).withPack200().to(destination);

Decompress.compressedFile(source).withPack200()//
  .andMode(Pack200Strategy.TEMP_FILE)//
  .andProperties(new HashMap<String, String>())//
  .to(destination);
```