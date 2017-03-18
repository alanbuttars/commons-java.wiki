See [https://en.wikipedia.org/wiki/Zip_(file_format)](https://en.wikipedia.org/wiki/Zip_(file_format)).

### Compression ###
```java
File source = new File("test");
File destination = new File("test.zip");
Compress.directory(source).withZip().to(destination);

Compress.directory(source).withZip()//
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
File source = new File("test.zip");
File destination = new File("test");
Decompress.archive(source).withZip().to(destination);

Decompress.archive(source).withZip()//
  .andAllowStoredEntriesWithDataDescriptor(false)//
  .andEncoding("UTF16")//
  .andUseUnicodeExtraFields(false)//
  .to(destination);
```