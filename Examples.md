# `rbh-sync`

Here is an example of rbh-sync to see if you can reproduce the results:
```
mkdir tmp
cd tmp

touch a
truncate -s 30 b
mkdir c

rbh-sync rbh:posix:. rbh:mongo:blob

mongo blob
> db.entries.find()
{ "_id" : BinData(0,"AQCBAAAAAdeAAQAAAAC1AANe"), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 541408502 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 295407218 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220865), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "nlink" : 3, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(33), "type" : 16384, "uid" : 0 }, "xattrs" : { "nb_children" : NumberLong(3) }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }
{ "_id" : BinData(0,"AQCBAAAAAteAAQAAAAAsj7pn"), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220866), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(0), "type" : 32768, "uid" : 0 }, "ns" : [ { "parent" : BinData(0,"AQCBAAAAAdeAAQAAAAC1AANe"), "name" : "a", "xattrs" : { "path" : "/a" } } ] }
{ "_id" : BinData(0,"AQCBAAAAA9eAAQAAAADHk1z+"), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220867), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(30), "type" : 32768, "uid" : 0 }, "ns" : [ { "parent" : BinData(0,"AQCBAAAAAdeAAQAAAAC1AANe"), "name" : "b", "xattrs" : { "path" : "/b" } } ] }
{ "_id" : BinData(0,"AQCBAAAAuxTOAQAAAAC+4eCj"), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 541408502 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(30282939), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "nlink" : 2, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(6), "type" : 16384, "uid" : 0 }, "xattrs" : { "nb_children" : NumberLong(0) }, "ns" : [ { "parent" : BinData(0,"AQCBAAAAAdeAAQAAAAC1AANe"), "name" : "c", "xattrs" : { "path" : "/c" } } ] }
```
