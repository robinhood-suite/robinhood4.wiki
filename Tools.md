In this section we describe what the different tools of the RobinHood4 suite can provide you and how to use them.

# General architecture

The RobinHood4 tool suite is articulated around 2 components: tools and plugins. We will only talk about the tools in this section, but you can check the [[Plugins]] section for more information about the other half of RobinHood4.

There are currently 6 tools available, with more being developped.  
<img width="597" height="399" alt="image" src="https://github.com/user-attachments/assets/0df69273-fdeb-45d9-b055-b8d61562edfa" />

# `rbh-sync`

As shown in the [[First Steps]] section, `rbh-sync` allows you to synchronize a storage system's metadata to a mirror system. It is done by first iterating through each entry in the source system, and then inserting each entry in the destination mirror.

By default, if an error occurs during an entry-related operation (i.e. not memory management or command usage), a log is outputted and the error is skipped over, so as to not stop a potentially long synchronization of a large system. This behaviour can however be changed by using the `--no-skip` flag, so that the command fails at the first error encountered.
```
$ touch blob
$ chmod 000 blob
$ rbh-sync rbh:posix:blob rbh:mongo:test1
Failed to open '/': Permission denied (13)
Synchronization of 'blob' skipped
$ echo $?
0

$ rbh-sync rbh:posix:blob rbh:mongo:test2 --no-skip
Failed to open '/': Permission denied (13)
rbh-sync: rbh_backend_filter_fsentries: Permission denied
$ echo $?
13
```

If you want to synchronize only a single entry, use the `--one` flag, so that if the requested entry is a directory, its content isn't examined. This can be particularly useful to synchronize just a directory and not its whole content.
```
# Here, `robinhood4` is the directory holding the main repository
$ rbh-sync rbh:posix:robinhood4 rbh:mongo:test1 
$ mongo --quiet test1 --eval "db.entries.count()"
6602

$ rbh-sync rbh:posix:robinhood4 rbh:mongo:test2 --one
$ mongo --quiet test2 --eval "db.entries.count()"
1
```

When synchronizing an entry, all of the plugin-relevant metadata is retrieved, but this can be changed by using the `--field` option and specifying the fields to add or remove. For instance, for the POSIX plugin, we retrieve by default all [statx](https://man7.org/linux/man-pages/man2/statx.2.html) information, the [extended attributes](https://man7.org/linux/man-pages/man7/xattr.7.html) and a few miscellaneous information.
To change this, you can set or unset some fields with `--field [+-]FIELD`, with `FIELD` the field to add or remove.
```
$ rbh-sync rbh:posix:doc rbh:mongo:test1
$ mongo test1 --quiet --eval "db.entries.find()"
{ "_id" : BinData(0,"AQCBAAAA5fkGAAAAAACLrJDr"), "statx" : { "atime" : { "sec" : NumberLong(1753263439), "nsec" : 574212367 }, "blksize" : 4096, "blocks" : NumberLong(0), "btime" : { "sec" : NumberLong(1753263439), "nsec" : 574212367 }, "ctime" : { "sec" : NumberLong(1753263439), "nsec" : 574212367 }, "dev" : { "major" : 252, "minor" : 2 }, "gid" : 1001, "ino" : NumberLong(457189), "mode" : 509, "mtime" : { "sec" : NumberLong(1753263439), "nsec" : 574212367 }, "nlink" : 2, "rdev" : { "major" : 0, "minor" : 0 }, "size" : NumberLong(6), "type" : 16384, "uid" : 1001 }, "xattrs" : { "nb_children" : NumberLong(0) }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }

$ rbh-sync rbh:posix:doc rbh:mongo:test2 --field -statx
$ mongo test2 --quiet --eval "db.entries.find()"
{ "_id" : BinData(0,"AQCBAAAA5fkGAAAAAACLrJDr"), "xattrs" : { "nb_children" : NumberLong(0) }, "ns" : [ { "parent" : BinData(0,""), "name" : "", "xattrs" : { "path" : "/" } } ] }
```
More information is available on the fields that can activated/deactivated in the tool's helper.

# Uniform Resource Identifier

One of the major concept of each tool's usage is the [URIs](https://datatracker.ietf.org/doc/html/rfc3986), which identify resources to act upon.

For RobinHood, they are mainly composed of the `rbh` scheme and a query dependant on the `plugin` being used and a location within it.
Here are examples of valid URIs for RobinHood4:
```
rbh:posix:/tmp
rbh:lustre:/mnt/lustre/
rbh:mongo:blob
rbh:mpi-file:dummy
```