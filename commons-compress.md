The Apache Commons Compress project [here](https://commons.apache.org/proper/commons-compress/index.html) is a powerful API supporting compression and decompression actions on a bunch of different file types. My library attempts to make that API very simple to use without sacrificing its extensibility.

Currently, the following file types are supported:

| File type           | Category        | Compression             | Decompression           |
| ------------------- | --------------- | -----------------------:| -----------------------:|
| [7z](#7z)           | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| [ar](#ar)           | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| [arj](#arj)         | archive         |                         | :ballot_box_with_check: |
| [bzip2](#bzip2)     | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [cpio](#cpio)       | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| [deflate](#deflate) | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [dump](#dump)       | archive         |                         | :ballot_box_with_check: |
| [gzip](#gzip)       | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [jar](#jar)         | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| [lzma](#lzma)       | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [pack200](#pack200) | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [snappy](#snappy)   | compressed file |                         | :ballot_box_with_check: |
| [tar](#tar)         | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| [xz](#xz)           | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| [z](#z)             | compressed file |                         | :ballot_box_with_check: |
| [zip](#zip)         | archive         | :ballot_box_with_check: | :ballot_box_with_check: |

The usage is pretty basic. Below are examples for default and custom implementations. Take a look:

### 7z ###
```java
/* Compression (encryption not supported) */
File source = new File("test");
File destination = new File("test.7z");
Compress.directory(source).with7z().to(destination);

List<? extends SevenZMethodConfiguration> contentMethods = Collections.singletonList(new SevenZMethodConfiguration(SevenZMethod.LZMA));
Compress.directory(source).with7z().andContentMethods(contentMethods).to(destination);
```

```java
/* Decompression */
File source = new File("test.7z");
File destination = new File("test");
Decompress.archive(source).with7z().to(destination);

Decompress.archive(source).with7z()//
  .andDecryptWithPassword("password123!".getBytes())//
  .to(destination);
```

### ar ###
```java
/* Compression */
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

```java
/* Decompression */
File source = new File("test.a");
File destination = new File("test");
Decompress.archive(source).withAr().to(destination);
```

### arj ###
Compression not supported

```java
/* Decompression */
File source = new File("test.arj");
File destination = new File("test");
Decompress.archive(source).withArj().to(destination);

Decompress.archive(source).withArj().andEncoding("UTF16").to(destination);
```

### bzip2 ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.bz2");
Compress.file(source).withBzip2().to(destination);

Compress.file(source).withBzip2()//
  .andBlockSize(BZip2Constants.MIN_BLOCKSIZE)//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.bz2");
File destination = new File("test.txt");
Decompress.compressedFile(source).withBzip2().to(destination);

Decompress.compressedFile(source).withBzip2()//
  .andDecompressConcatenated(true)//
  .to(destination);
```

### cpio ###
```java
/* Compression */
File source = new File("test");
File destination = new File("test.cpio");
Compress.directory(source).withCpio().to(destination);

Compress.directory(source).withCpio()//
  .andBlockSize(CpioConstants.BLOCK_SIZE)//
  .andEncoding(CharsetNames.UTF_16)//
  .andFormat(CpioConstants.FORMAT_NEW_CRC)//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.cpio");
File destination = new File("test.txt");
Decompress.archive(source).withCpio().to(destination);

Decompress.archive(source).withCpio()//
  .andBlockSize(CpioConstants.BLOCK_SIZE)//
  .andEncoding(CharsetNames.UTF_16)//
  .to(destination);
```

### deflate ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.deflate");
Compress.file(source).withDeflate().to(destination);

Compress.file(source).withDeflate()//
  .andParameters(new DeflateParameters())//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.deflate");
File destination = new File("test.txt");
Decompress.compressedFile(source).withDeflate().to(destination);

Decompress.compressedFile(source).withDeflate()//
  .andParameters(new DeflateParameters())//
  .to(destination);
```

### dump ###
Compression not supported

```java
/* Decompression */
File source = new File("test.dump");
File destination = new File("test");
Decompress.archive(source).withDump().to(destination);

Decompress.archive(source).withDump().andEncoding("UTF16").to(destination);
```

### gzip ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.gz");
Compress.file(source).withGzip().to(destination);

Compress.file(source).withGzip()//
  .andParameters(new GzipParameters())//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.gz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withGzip().to(destination);

Decompress.compressedFile(source).withGzip()//
  .andDecompressConcatenated(true)//
  .to(destination);
```

### jar ###
```java
/* Compression */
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

```java
/* Decompression */
File source = new File("test.jar");
File destination = new File("test");
Decompress.archive(source).withJar().to(destination);

Decompress.archive(source).withJar()//
  .andEncoding("UTF16")//
  .to(destination);
```

### lzma ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.lzma");
Compress.file(source).withLzma().to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.lzma");
File destination = new File("test.txt");
Decompress.compressedFile(source).withLzma().to(destination);
```

### pack200 ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.pack");
Compress.file(source).withPack200().to(destination);

Compress.file(source).withPack200()//
  .andMode(Pack200Strategy.TEMP_FILE)//
  .andProperties(new HashMap<String, String>())//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.pack");
File destination = new File("test.txt");
Decompress.compressedFile(source).withPack200().to(destination);

Decompress.compressedFile(source).withPack200()//
  .andMode(Pack200Strategy.TEMP_FILE)//
  .andProperties(new HashMap<String, String>())//
  .to(destination);
```

### snappy ###
Compression not supported

```java
/* Decompression of standard snappy */
File source = new File("test.txt.sz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withSnappy().to(destination);

Decompress.compressedFile(source).withSnappy()//
  .andBlockSize(SnappyCompressorInputStream.DEFAULT_BLOCK_SIZE)//
  .to(destination);

/* Decompression of framed snappy */
FramedSnappyDialect dialect = FramedSnappyDialect.IWORK_ARCHIVE;
Decompress.compressedFile(source).withFramedSnappy()//
  .andDialect(FramedSnappyDialect.IWORK_ARCHIVE)//
  .to(destination);
```

### tar ###
```java
/* Compression */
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

```java
/* Decompression */
File source = new File("test.tar");
File destination = new File("test");
Decompress.archive(source).withTar()//
  .andBlockSize(TarConstants.DEFAULT_BLKSIZE)//
  .andEncoding("UTF8")//
  .andRecordSize(TarConstants.DEFAULT_RCDSIZE)//
  .to(destination);
```

### xz ###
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

### z ###
Compression not supported

```java
/* Decompression */
File source = new File("test.txt.z");
File destination = new File("test.txt");
Decompress.compressedFile(source).withZ().to(destination);
```

### zip ###
```java
/* Compression */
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

```java
/* Decompression */
File source = new File("test.zip");
File destination = new File("test");
Decompress.archive(source).withZip().to(destination);

Decompress.archive(source).withZip()//
  .andAllowStoredEntriesWithDataDescriptor(false)//
  .andEncoding("UTF16")//
  .andUseUnicodeExtraFields(false)//
  .to(destination);
```