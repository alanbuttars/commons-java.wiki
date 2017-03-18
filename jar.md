See [https://en.wikipedia.org/wiki/JAR_(file_format)](https://en.wikipedia.org/wiki/JAR_(file_format)).

### Compression ###
```java
File source = new File("test");
File destination = new File("test.jar");
Compress.directory(source).withJar().to(destination);

Compress.directory(source).withJar()//
  .andComment("Java package comment")//
  .andEncoding("UTF16")//
  .andFallbackToUTF8(false)//
  .andLevel(ZipArchiveOutputStream.DEFAULT_COMPRESSION)//
  .andMethod(ZipEntry.DEFLATED)//
  .andUnicodeExtraFieldPolicy(UnicodeExtraFieldPolicy.ALWAYS)//
  .andUseLanguageEncoding(true)//
  .andZip64Mode(Zip64Mode.ALWAYS)//
  .to(destination);
```

### Decompression ###
```java
File source = new File("test.jar");
File destination = new File("test");
Decompress.archive(source).withJar().to(destination);

Decompress.archive(source).withJar()//
  .andEncoding("UTF16")//
  .to(destination);
```