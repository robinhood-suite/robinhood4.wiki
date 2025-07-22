# Using RobinHood4

## Synchronizing metadata

With the RobinHood4 suite installed and MongoDB database ready, you can start mirroring your POSIX filesystem to a database.

First, create a small file tree:
```
mkdir test_dir
touch test_dir/test_file
```

Then use `rbh-sync` to synchronize this small file tree to a database using [Uniform Resource Identifiers](https://datatracker.ietf.org/doc/html/rfc3986):
```
rbh-sync rbh:posix:test_dir rbh:mongo:test_database
```

Here, you are synchronizing the metadata of the directory `test_dir` and all of its tree, to a database called `test_database`.
If no issue occurs, you can check the content of the database like so:
```
$ mongo test_database --quiet --eval "db.entries.find()"
{ "_id" : BinData(0,"AQCBAAAAkvZDAQAAAACSDlvT"), "statx" : { "atime" : { "sec" : NumberLong(1753190536), "nsec" : 911164307 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1753190536), "nsec" : 911164307 }, "ctime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(21231250), "mode" : 493, "mtime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "nlink" : 2, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(23), "type" : 16384, "uid" : 0 }, "xattrs" : { "nb_children" : NumberLong(1) }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }
{ "_id" : BinData(0,"AQCBAAAAlfZDAQAAAACnkz08"), "statx" : { "atime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "ctime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 0, "ino" : NumberLong(21231253), "mode" : 420, "mtime" : { "sec" : NumberLong(1753190542), "nsec" : 264192234 }, "nlink" : 1, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(0), "type" : 32768, "uid" : 0 }, "ns" : [ { "parent" : BinData(0,"AQCBAAAAkvZDAQAAAACSDlvT"), "name" : "test_file", "xattrs" : { "path" : "/test_file" } } ] }
```

This will call the `mongo` command on the `test_database` database, and execute the `db.entries.find()` command on it.
This basically tells Mongo to print out all information available in the `entries` collection of the database (which contains the mirrored metadata from the `test_dir` directory).

## Querying the mirror system

You can now querry this mirror system using the `rbh-find` command (which is a close clone of [GNU's find](https://man7.org/linux/man-pages/man1/find.1.html) command) and the URI of the same database:
```
$ rbh-find rbh:mongo:test_database
/
/test_file
```

You can see the two entries' paths displayed, however they are displayed in relation to the URI we used for synchronization. Since we used the `test_dir` directory as a starting point (or `mount point` as we call it), all paths are recorded as if `test_dir` was the root of the filesystem.

Therefore, the directory itself is stored as `/`, and the `test_file` entry in directly under it, thus `/test_file`.

Using the `rbh-find` command, you can also give it predicates to filter the entries to print.
For instance, you can filter by the type of the entry:
```
rbh-find rbh:mongo:test_database -type f    # Only print 'files'
/test_file
```

And you completed your first steps with RobinHood4!

To get more insights into what it allows you to do, check the [[Advanced usage]] section.