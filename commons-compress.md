The Apache Commons Compress project [here](https://commons.apache.org/proper/commons-compress/index.html) is a powerful API supporting compression and decompression actions on a bunch of different file types. My library attempts to make that API very simple to use without sacrificing its extensibility.

## Supported file types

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