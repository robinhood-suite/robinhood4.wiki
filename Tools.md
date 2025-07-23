In this section we describe what the different tools of the RobinHood4 suite can provide and and how to use them.

# General architecture

The RobinHood4 tool suite is articulated around 2 components: tools and plugins. We will only talk about the tools in this section, but you can check the [[Plugins]] section for more information about the other half of RobinHood4.

There are currently 7 tools available, with more being developed.  
<img width="441" height="271" alt="RBH4_architecture" src="https://github.com/user-attachments/assets/c1604494-900e-43da-90d5-08be317bb203" />

To refer to your system resources, all tools use at least one URI.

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

The location is these correspond to what we call a `mount point`. All entries under it will be examined, and every path, name or plugin-related information will be based around that mount point. For instance, if you a file `test` in the `/tmp` directory, and synchronize that directory, the entry `test` in your mirror system will have its path recorded as `/test`, and not `/tmp/test`.

# `rbh-sync`

As shown in the [[First Steps]] section, `rbh-sync` allows you to synchronize a storage system's metadata to a mirror system. It is done by first iterating through each entry in the source system, and then inserting each entry in the destination mirror.

The tool requires two URIs to work: a source system from which to examine and extract metadata from, and a destination system in which to copy the metadata. Therefore, you must use a system which can be read from as source, and a system that can be written to as destination. They can be the same one (for instance to do a snapshot of the Mongo database), but are generally a storage system and a database (for instance a POSIX system to a Mongo database).

<!--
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
-->

# `rbh-fsevents`

If you want to mirror a system's metadata, you must first go through each entry in it, and copy its information into the mirror; that's the goal of `rbh-sync`. However, when done, you only have a snapshot of the system, and it most likely has already changed since the synchronization ended. Even more, the first entry synchronized may have already changed by the time the second one is synchronized.

In this case, you're left with two options: synchronizing again, which has the same issues, or using `rbh-fsevents`. This tool allows you to update a mirror system using events recorded by the original system. Using these, you can have an up-to-date mirror, and accurately know the system's usage and apply politics.

The tool requires 2 URIs: one from which to read events, and another containing the entries to update. It is also divided in 3 parts.

## The source

This is where the events are retrieved from. Currently, only two plugins have readable source events: the Hestia events and the Lustre changelogs. In both cases, the tool reads each event from the source, convert them to a new entry (according to the information the event provides), and sends the entry to the next part of the tool.

The source from which to read events should be specified to the tool with a URI, but with a special schema `src`, since they aren't events created by RobinHood4:
```
# Note here the `src` scheme of the first URI
rbh-fsevents src:lustre:lustre-MDT0000 rbh:mongo:test
             <--------source--------->
```

## The enrichment

When an event is read from the source, it may not have all the information about the new entry. For instance, a Lustre changelog can tell a file has been updated, but it won't say when or its new size. We therefore need a way to retrieve this information, and that's with the enrichment of the entry.

As it examines events, the source will also specify a list of values to `enrich` (i.e. retrieve), so that the enrichment part can fetch these information, and only the necessary ones. It can then update the entry the source created with the additional information. At this point, this new entry is a perfect replica of the original's metadata, and it can be transferred to the third component of the tool.

To enrich events read from the source, you must use the `--enrich` option, and give it a URI corresponding to the system holding the entries the events are about. For instance, for Lustre changelogs, you may give the URI corresponding to the Lustre mount point. The enrichment is not mandatory for the tool to work, but it is if you try to update entries in a RobinHood4 backend.
```
# Note here the `--enrich` with a URI to the Lustre mount point
rbh-fsevents src:lustre:lustre-MDT0000 --enrich rbh:lustre:/mnt/lustre rbh:mongo:test
                                       <----------enrichment--------->
```

## The sink

After reading events and enriching them, the tool can finally update the entries in the destination system with its sink component. However, it is not necessary that the destination already know about all the entries being updated, if the entry doesn't exist in it, it will simply be created. For instance, if a creation event is detected, it most likely doesn't exist in the destination system, and so it will also be created.

The sink is given as URI to the tool, and corresponds to the second mandatory URI:
```
rbh-fsevents src:lustre:lustre-MDT0000 rbh:mongo:test
                                       <----sink---->
```

# `rbh-find`

After populating your mirror system, you are now able to query entries in it and filter them. This is done with `rbh-find` tool. It takes a URI pointing to the mirror system, will iterate through every entry, and do an action of each. By default, it will simply print the path of each entry (respective to the mount point used for synchronization/update of course).
```
$ ls test_dir
a  b
$ rbh-sync rbh:posix:test_dir rbh:mongo:test
$ rbh-find rbh:mongo:test
/a
/b
/
```

To filter entries, you can use predicates which can take arguments, and to do more than just print the path, you can specify actions. Overall, this command is a close twin of [GNU's find](https://man7.org/linux/man-pages/man1/find.1.html) command, so unless stated otherwise in the command's helper, every predicate or action GNU's find allows is allowed by RobinHood4 `rbh-find`.
```
[root@vm0 lustre]# rbh-find rbh:mongo:test -type f
/b
/a
[root@vm0 lustre]# rbh-find rbh:mongo:test -type f -printf "%p %t\n"
/a Wed Jul 23 11:19:04 2025
/b Wed Jul 23 11:20:42 2025
```

A major difference with GNU's find though is that `rbh-find` can handle per-plugin predicates, meaning that if a plugin records a new type of information and defines how to filter it, then it is usable by `rbh-find`:
```
$ touch test_entry
$ lfs hsm_archive test_entry
$ rbh-sync rbh:lustre:. rbh:mongo:test2
$ rbh-find rbh:mongo:test2 -hsm-state archived
/test_entry
```

All additional predicates defined by the plugins are specified in the command's helper when given that plugin:
```
rbh-find --help lustre    # To print all Lustre-defined predicates
```

# `rbh-report`

To get a list of files that match certain criteria, you can use `rbh-find`, but to agglomerate information and get statistics about your system's usage, `rbh-report` is the better tool. It will take in the URI of your mirror system, and an `--output` parameter that specifies how data should be agglomerated.

For instance, you can retrieve the total `statx.size` of the entries in your mirror, the maximum `statx.size` and the average `statx.size` all in one command:
```
$ rbh-report rbh:mongo:test --output "sum(statx.size),max(statx.size),avg(statx.size)"
 sum(statx.size) | max(statx.size) | avg(statx.size) 
-----------------------------------------------------
            8192 |            4096 |            2730
```

By default, all the entries are grouped into a single one, but if you want information about different categories, you can use the `--group-by` option and specify on what data should the groups be done. For instance, show the same information as above, but differentiate between files and directories:
```
$ rbh-report rbh:mongo:test --group-by "statx.type" --output "sum(statx.size),max(statx.size),avg(statx.size)"
 statx.type || sum(statx.size) | max(statx.size) | avg(statx.size) 
-------------------------------------------------------------------
  directory ||            4096 |            4096 |            4096 
       file ||            4096 |            2048 |            1024 
```

You can also group on multiple values, for instance on `statx.type` and `statx.uid` to show per information per user and per file type.

# `rbh-info`

If you handle multiple mirror system or want to get more information about the different plugins of RobinHood4, use the `rbh-info` tool. It can show you the list of installed plugins, how other tools can interact with them, and more general information about the mirror systems, like the number of entries or its actual size.
```
$ rbh-info -l
List of installed backends:
- posix
- mongo
$ rbh-info mongo
Capabilities of mongo:
- filter: rbh-find [source]
- synchronisation: rbh-sync [source]
- update: rbh-sync [target]
- branch: rbh-sync [source for partial processing]
$ rbh-info rbh:mongo:test --count --size
3
2.08 KB
```

# Retention

The last 2 tools are part of the retention feature, which currently only works for POSIX filesystems. It allows you to set a retention date on entries, which is then converted by `rbh-sync` or `rbh-fsevents` to an expiration date. With this, certain actions like archival or removal can be automatically done when entries expire.

The retention date given can be an absolute one, i.e. 03/04/2025 at 3PM, or a relative one, i.e. 3 days after the entry's last modification.

The retention logic applied is different between regular files and directories. For files, if an entry expires, we simply act upon it (archival, removal, ...). However for directories, we first check its content to see if any file or directory in it has been modified more recently. If that is the case, and this modification time + the retention date set on the initial directory is farther from the current date, then we move back the expiration date of the directory.

Effectively, that means an expiration date set on a directory applies to its whole content, but not in such a way that each entry in that directory has a expiration date set.

The two tools associated with this feature are:
 * The `rbh-retention` tool, which allows you and regular users to set a retention date on entries, see them, and see their expiration date.
```
$ rbh-retention test_file
'/mnt/lustre/test_file' has no retention date set
$ rbh-retention test_file 3PM
$ rbh-retention test_file
'/mnt/lustre/test_file' is set to expire on 'Wed Jul 23 15:00:00 UTC 2025'
```

 * The `rbh-update-retention` tool, which allows you to update the expiration date of directories based on the retention logic explained above.
```
$ mkdir test
$ touch test/test_file
$ rbh-retention test "30 seconds" --relative
$ rbh-sync rbh:retention:test rbh:mongo:test3

$ sleep 10
$ touch -m test/test_file 
$ rbh-sync rbh:retention:test rbh:mongo:test3

$ rbh-update-retention rbh:mongo:test3 test
Directory '/' expiration date is set to 'Wed Jul 23 13:54:14 2025'
The last accessed file in it was accessed on 'Wed Jul 23 13:54:24 UTC 2025'
Expiration of the directory should occur '+30' seconds after it's last usage
Changing the expiration date of '/' to 'Wed Jul 23 13:54:54 UTC 2025'

$ sleep 30
$ rbh-update-retention rbh:mongo:test3 test
Directory '/' expiration date is set to 'Wed Jul 23 13:54:54 2025'
The last accessed file in it was accessed on 'Wed Jul 23 13:54:24 UTC 2025'
Directory '/' has expired
```