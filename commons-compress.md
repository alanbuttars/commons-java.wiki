The Apache Commons Compress project [here](https://commons.apache.org/proper/commons-compress/index.html) is a powerful API supporting compression and decompression actions on a bunch of different file types. My library attempts to make that API very simple to use without sacrificing its extensibility.

Currently, 16 different file types are supported:

| File type | Category        | Compression             | Decompression           |
| --------- | --------------- | -----------------------:| -----------------------:|
| 7z        | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| ar        | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| arj       | archive         |                         | :ballot_box_with_check: |
| cpio      | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| dump      | archive         |                         | :ballot_box_with_check: |
| jar       | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| tar       | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| zip       | archive         | :ballot_box_with_check: | :ballot_box_with_check: |
| bzip2     | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| deflate   | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| gzip      | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| lzma      | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| pack200   | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| snappy    | compressed file |                         | :ballot_box_with_check: |
| xz        | compressed file | :ballot_box_with_check: | :ballot_box_with_check: |
| z         | compressed file |                         | :ballot_box_with_check: |


## Compress.file(File)
## Compress.directory(File)
## Decompress.compressedFile(File)
## Decompress.archive(File)