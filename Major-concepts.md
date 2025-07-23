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

# Mount points (WIP)

The location is these correspond to what we call a `mount point`. All entries under it will be examined, and every path, name or plugin-related information will be based around that mount point. For instance, if you a file `test` in the `/tmp` directory, and synchronize that directory, the entry `test` in your mirror system will have its path recorded as `/test`, and not `/tmp/test`.