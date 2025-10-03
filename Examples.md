All of these examples are run using the default configuration file and backends available in it.
The IDs and binary values have been removed for readability's sake.

For the Lustre examples, we use the Hierarchical Storage Management feature, which allows us to archive data in backends for long-duration safekeeping. If you do not have this feature set up or do not know how to use it, just ignore the related lines (they generally contain `hsm` in them). 

# `rbh-sync`

Here are examples of rbh-sync to see if you can reproduce the results:

## POSIX

With the POSIX plugin:
```
mkdir tmp
cd tmp

touch a
truncate -s 30 b
mkdir c

rbh-sync rbh:posix:. rbh:mongo:blob

mongo blob
> db.entries.find()
{ "_id" : BinData(0,"..."), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 541408502 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 295407218 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220865), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "nlink" : 3, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(33), "type" : 16384, "uid" : 0 }, "xattrs" : { "nb_children" : NumberLong(3) }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }
{ "_id" : BinData(0,"..."), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220866), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 296407224 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(0), "type" : 32768, "uid" : 0 }, "ns" : [ { "parent" : BinData(0,"..."), "name" : "a", "xattrs" : { "path" : "/a" } } ] }
{ "_id" : BinData(0,"...+"), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(25220867), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 528408434 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(30), "type" : 32768, "uid" : 0 }, "ns" : [ { "parent" : BinData(0,"..."), "name" : "b", "xattrs" : { "path" : "/b" } } ] }
{ "_id" : BinData(0,"..."), "statx" : { "atime" : { "sec" : NumberLong(1758102009), "nsec" : 541408502 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "ctime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(30282939), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102009), "nsec" : 529408439 }, "nlink" : 2, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(6), "type" : 16384, "uid" : 0 }, "xattrs" : { "nb_children" : NumberLong(0) }, "ns" : [ { "parent" : BinData(0,"..."), "name" : "c", "xattrs" : { "path" : "/c" } } ] }
```

Of course some values will be different, like the times or IDs, but you should see the same `size`, `type`, `name` and `path` as shown above.

## Lustre

With the POSIX plugin + Lustre extension, which requires to be in a Lustre directory (the mount point `/mnt/lustre` for instance):
```
mkdir tmp
cd tmp

lfs setstripe -c 2 a
lfs mkdir -c 2 b
touch c
lfs hsm_archive c

rbh-sync rbh:lustre:. rbh:mongo:blob2

mongo blob2
> db.entries.find()
{ "_id" : BinData(0,"...="), "statx" : { "atime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "blksize" : 4096, "blocks" : NumberLong(8), "btime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "ctime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "dev" : { "major" : 1273, "minor" : 181606 }, "gid" : 0, "ino" : NumberLong("144115205322833921"), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "nlink" : 3, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(4096), "type" : 16384, "uid" : 0 }, "xattrs" : { "fid" : BinData(0,"...=="), "mdt_count" : 1, "mdt_index" : 0, "nb_children" : NumberLong(3), "trusted" : { "link" : BinData(0,"3/..."), "lma" : BinData(0,"...") } }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }
{ "_id" : BinData(0,"...="), "statx" : { "atime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "blksize" : 4096, "blocks" : NumberLong(16), "btime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "ctime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "dev" : { "major" : 1273, "minor" : 181606 }, "gid" : 0, "ino" : NumberLong("162129603832315906"), "mode" : 493, "mtime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "nlink" : 2, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(8192), "type" : 16384, "uid" : 0 }, "xattrs" : { "child_mdt_idx" : [ 1, 3 ], "fid" : BinData(0,"...=="), "mdt_count" : 2, "mdt_hash" : 3, "mdt_hash_flags" : 0, "mdt_index" : 1, "nb_children" : NumberLong(0), "trusted" : { "link" : BinData(0,"3/...=="), "lma" : BinData(0,"..."), "lmv" : BinData(0,"...==") } }, "ns" : [ { "parent" : BinData(0,"...="), "name" : "b", "xattrs" : { "path" : "/b" } } ] }

{ "_id" : BinData(0,"...="), "statx" : { "atime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "blksize" : 4194304, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "ctime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "dev" : { "major" : 1273, "minor" : 181606 }, "gid" : 0, "ino" : NumberLong("144115205322833923"), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(0), "type" : 32768, "uid" : 0 }, "xattrs" : { "comp_flags" : [ 0 ], "fid" : BinData(0,"BAQAAAIAAAADAAAAAAAAAA=="), "flags" : 0, "gen" : 0, "lustre" : { "lov" : BinData(0,"0AvRCwEAAAADAAAAAAAAAAQEAAACAAAAAAAQAAEAAAACAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAA=") }, "magic" : "LOV_USER_MAGIC_V1", "mdt_index" : 0, "ost" : [ NumberLong(1) ], "pattern" : [ NumberLong(0) ], "pool" : [ "" ], "stripe_count" : [ NumberLong(1) ], "stripe_size" : [ NumberLong(1048576) ], "trusted" : { "link" : BinData(0,"3/...=="), "lma" : BinData(0,"..."), "lov" : BinData(0,"...=") }, "hsm_archive_id" : 1, "hsm_state" : 9 }, "ns" : [ { "parent" : BinData(0,"...="), "name" : "c", "xattrs" : { "path" : "/c" } } ] }
{ "_id" : BinData(0,"...="), "statx" : { "atime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "blksize" : 4194304, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "ctime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "dev" : { "major" : 1273, "minor" : 181606 }, "gid" : 0, "ino" : NumberLong("144115205322833922"), "mode" : 420, "mtime" : { "sec" : NumberLong(1758102791), "nsec" : 0 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(0), "type" : 32768, "uid" : 0 }, "xattrs" : { "comp_flags" : [ 0 ], "fid" : BinData(0,"...=="), "flags" : 0, "gen" : 0, "lustre" : { "lov" : BinData(0,"...=") }, "magic" : "LOV_USER_MAGIC_V1", "mdt_index" : 0, "ost" : [ NumberLong(3), NumberLong(0) ], "pattern" : [ NumberLong(0) ], "pool" : [ "" ], "stripe_count" : [ NumberLong(2) ], "stripe_size" : [ NumberLong(1048576) ], "trusted" : { "link" : BinData(0,"3/...=="), "lma" : BinData(0,"..."), "lov" : BinData(0,"...=") } }, "ns" : [ { "parent" : BinData(0,"...="), "name" : "a", "xattrs" : { "path" : "/a" } } ] }
```

Here, the `stripe_count` for `/a` should be `2`, the `mdt_count` for `/b` should be `2`, `/c` should have an `hsm_archive_id` set and `hsm_state` set to `9`.

# `rbh-find`

## POSIX

Using the `blob` database created earlier, we can get the following with `rbh-find`:
```
rbh-find rbh:mongo:blob
/c
/
/a
/b

rbh-find rbh:mongo:blob -type f
/a
/b

rbh-find rbh:mongo:blob -size +10c
/
/b

rbh-find rbh:mongo:blob -path "*c*"
/c
```

## Lustre

Using the `blob2` database created earlier, we can get the following with `rbh-find`:
```
rbh-find rbh:mongo:blob2 -hsm-state archived
/c

rbh-find rbh:mongo:blob2 -stripe-count 2
/a

rbh-find rbh:mongo:blob2 -mdt-count 2 -or -type d
/
/b
```

# `rbh-report`

Using the `blob` database created earlier, we can get the following with `rbh-report`:
```
rbh-report rbh:mongo:blob --group-by "statx.type" --output "max(statx.size)"
 statx.type || max(statx.size) 
-------------------------------
  directory ||              33 
       file ||              30 

rbh-report rbh:mongo:blob --group-by "statx.type" --output "max(statx.size),sum(statx.size)"
 statx.type || max(statx.size) | sum(statx.size) 
-------------------------------------------------
  directory ||              33 |              39 
       file ||              30 |              30 

rbh-report rbh:mongo:blob --group-by "statx.type,statx.size" --output "avg(statx.size)"
 statx.type | statx.size || avg(statx.size) 
--------------------------------------------
  directory |          6 ||               6 
  directory |         33 ||              33 
       file |          0 ||               0 
       file |         30 ||              30 

rbh-report rbh:mongo:blob --output "max(statx.size)" -type f
 max(statx.size) 
-----------------
              30 
```