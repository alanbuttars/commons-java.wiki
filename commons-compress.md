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

byte[] password = "password123!".getBytes();
Decompress.archive(source).with7z().andDecryptWithPassword(password).to(destination);
```

### ar ###
```java
/* Compression */
File source = new File("test");
File destination = new File("test.a");
Compress.directory(source).withAr().to(destination);

int groupId = 0;
int userId = 0;
int longFileMode = ArArchiveOutputStream.LONGFILE_ERROR;
int mode = 33188;
Compress.directory(source).withAr()//
  .andGroupId(groupId)//
  .andUserId(userId)//
  .andLongFileMode(longFileMode)//
  .andMode(mode)//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.a");
File destination = new File("test");
Decompress.archive(source).withAr().to(destination);
```

### arj ###
**Compression not supported**

```java
/* Decompression */
File source = new File("test.arj");
File destination = new File("test");
Decompress.archive(source).withArj().to(destination);

String encoding = "UTF16";
Decompress.archive(source).withArj().andEncoding(encoding).to(destination);
```

### bzip2 ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.bz2");
Compress.file(source).withBzip2().to(destination);

int blockSize = BZip2Constants.MIN_BLOCKSIZE;
Compress.file(source).withBzip2().andBlockSize(blockSize).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.bz2");
File destination = new File("test.txt");
Decompress.compressedFile(source).withBzip2().to(destination);

boolean decompressConcatenated = true;
Decompress.compressedFile(source).withBzip2().andDecompressConcatenated(decompressConcatenated).to(destination);
```

### cpio ###
```java
/* Compression */
File source = new File("test");
File destination = new File("test.cpio");
Compress.directory(source).withCpio().to(destination);

int blockSize = CpioConstants.BLOCK_SIZE;
String encoding = CharsetNames.UTF_16;
short format = CpioConstants.FORMAT_NEW_CRC;
Compress.directory(source).withCpio()//
  .andBlockSize(blockSize)//
  .andEncoding(encoding)//
  .andFormat(format)//
  .to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.cpio");
File destination = new File("test.txt");
Decompress.archive(source).withCpio().to(destination);

int blockSize = CpioConstants.BLOCK_SIZE;
String encoding = CharsetNames.UTF_16;
Decompress.archive(source).withCpio()//
  .andBlockSize(blockSize)//
  .andEncoding(encoding)//
  .to(destination);
```

### deflate ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.deflate");
Compress.file(source).withDeflate().to(destination);

DeflateParameters parameters = new DeflateParameters();
Compress.file(source).withDeflate().andParameters(parameters).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.deflate");
File destination = new File("test.txt");
Decompress.compressedFile(source).withDeflate().to(destination);

DeflateParameters parameters = new DeflateParameters();
Decompress.compressedFile(source).withDeflate().andParameters(parameters).to(destination);
```

### dump (compression not supported) ###
```java
/* Decompression */
File source = new File("test.dump");
File destination = new File("test");
Decompress.archive(source).withDump().to(destination);

String encoding = "UTF16";
Decompress.archive(source).withDump().andEncoding(encoding).to(destination);
```

/* 
### gzip ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.gz");
Compress.file(source).withGzip().to(destination);

GzipParameters parameters = new GzipParameters();
Compress.file(source).withGzip().andParameters(parameters).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.gz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withGzip().to(destination);

boolean decompressConcatenated = true;
Decompress.compressedFile(source).andDecompressConcatenated(decompressConcatenated).to(destination);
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

Pack200Strategy mode = Pack200Strategy.TEMP_FILE;
Map<String, String> properties = new HashMap<String, String>();
Compress.file(source).withPack200().andMode(mode).andProperties(properties).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.pack");
File destination = new File("test.txt");
Decompress.compressedFile(source).withPack200().to(destination);

Pack200Strategy mode = Pack200Strategy.TEMP_FILE;
Map<String, String> properties = new HashMap<String, String>();
Decompress.compressedFile(source).withPack200().andMode(mode).andProperties(properties).to(destination);
```

### snappy (compression not supported) ###
**Compression not supported**
```java
/* Decompression of standard snappy */
File source = new File("test.txt.sz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withSnappy().to(destination);

int blockSize = SnappyCompressorInputStream.DEFAULT_BLOCK_SIZE;
Decompress.compressedFile(source).withSnappy().andBlockSize(blockSize).to(destination);

/* Decompression of framed snappy */
Decompress.compressedFile(source).withFramedSnappy().to(destination);

FramedSnappyDialect dialect = FramedSnappyDialect.IWORK_ARCHIVE;
Decompress.compressedFile(source).withFramedSnappy().andDialect(dialect).to(destination);
```

### xz ###
```java
/* Compression */
File source = new File("test.txt");
File destination = new File("test.txt.xz");
Compress.file(source).withXz().to(destination);

int preset = LZMA2Options.PRESET_MAX;
Compress.file(source).withXz().andPreset(preset).to(destination);
```

```java
/* Decompression */
File source = new File("test.txt.xz");
File destination = new File("test.txt");
Decompress.compressedFile(source).withXz().to(destination);

boolean decompressConcatenated = true;
Decompress.compressedFile(source).withXz().andDecompressConcatenated(decompressConcatenated).to(destination);
```

### z (compression not supported) ###
```java
/* Decompression */
File source = new File("test.txt.z");
File destination = new File("test.txt");
Decompress.compressedFile(source).withZ().to(destination);
```