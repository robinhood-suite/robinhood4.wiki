# Uniform Resource Identifier

One of the major concept of each tool's usage is the [URIs](https://datatracker.ietf.org/doc/html/rfc3986), which identify resources to act upon.

For RobinHood, they are mainly composed of:
 - the `rbh` scheme 
 - a `plugin` or `backend`
 - a `mount point` relevant to that `plugin` or `backend`.

Here are examples of valid URIs for RobinHood4:
```
rbh:posix:/tmp
rbh:lustre:/mnt/lustre/
rbh:mongo:blob
rbh:mpi-file:dummy.mpi
```

# Mount points

All entries under a mount point will be examined, and every path, name or plugin-related information will be based around that mount point. For instance, if you have a file `test` in the `/tmp` directory, and synchronize that directory, the entry `test` in your mirror system will have its path recorded as `/test`, and not `/tmp/test`. Moreover, the mount point itself will be recorded, with a name being an empty string and the path being `/`.

This allows RobinHood4 to work in a storage-system-agnostic fashion, as for instance, if you work with network filesystems, and synchronize your home on one node, then the resulting mirror will still be usable on another node, as long as your home is also available there.

# Backends

Using the [[Configuration File]], you can define additional `backends` that will be usable in URIs. Those backends will extend a base plugin, which means they will perform the same operations as that plugin. Moreover, each plugin can define a set of attributes that only it can understand and will change the behaviour of that backend. For instance, a backend extending the POSIX plugin can only define an iterator to use and enrichers with which to retrieve additional data.

An example of this is shown in the default configuration file:
```
backends:
    lustre-mpi:                                                                    
        extends: posix                                                             
        iterator: mfu                                                              
        enrichers:                                                                 
            - lustre   
```

Here, we define the `lustre-mpi` backend, meaning `rbh:lustre-mpi:/mnt/lustre` is now a valid URI. This backend:
 - extends the POSIX plugin, meaning the backend works like it and retrieves the same information
 - iterate with the MFU iterator, meaning the backend will go through each entry in the mount point with mpiFileUtils (instead of the default FTS algorithm)
 - enrich each entry with Lustre information, meaning the backend will use the Lustre extension to retrieve additional information about each entry

An important thing to note is that the name of a backend can be the same as the name of a plugin or extension. In that case, the backend will take priority over the extension/plugin. 

For instance:
```
backends:                                                                       
    posix:                                                                     
        extends: posix                                                          
        iterator: mfu                                                        
        enrichers:                                                              
            - retention                                                         
            - lustre  
```
Is a valid backend, and means using the URI `rbh:posix:/mnt/lustre` will iterate over each entry in `/mnt/lustre` with the MFU iterator and use the Lustre/retention extensions. Moreover, just using the POSIX plugin will *NOT* be doable anymore.