```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.xz");
Compress.file(source).withXz().to(destination);

Compress.file(source).withXz().andPreset(LZMA2Options.PRESET_MAX).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.xz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withXz().to(destination);

Decompress.compressedFile(source).withXz().andDecompressConcatenated(true).to(destination);
```