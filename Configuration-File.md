To configure RobinHood4, you can use the configuration file which is by default available at `/etc/robinhood4.d/default.yaml`. It contains a bunch of settings for configuring the tools of RobinHood4 and its plugins/extensions.

This configuration file is loaded by default, but that can be overriden with the `--config` option available in multiple tools. The file must use the [YAML](https://yaml.org/) format.

# Configuration parameters

## MongoDB plugin

There are two parameters available for the MongoDB plugin.
They are stored in the `mongo` section of the file.

### Connection string

The connection string tells the plugin where the MongoDB database is and how to connect to it.
The parameter takes the form of an URI.
```
mongo:
    address: "mongodb://localhost:27017"
```

If not provided, `localhost` and the default port of MongoDB (`27017`) are used.

### Cursor timeout

This parameter pertains to the timeout that may occur during a search in the database.
Due to how MongoDB works, a search in the database will yield multiple batches of entries, with each batch taking a certain amount of time to be retrieved.
If that amount is higher than the cursor timeout, then the plugin returns an error.
```
mongo:
    cursor_timeout: 300000
```

If not provided, the value of `INT32_MAX` is used instead.

## POSIX plugin

There is one parameter available for the POSIX plugin.

### Extended attributes map

This parameter defines how [extended attributes](https://man7.org/linux/man-pages/man7/xattr.7.html) should be read by the POSIX plugin. Using the xattr API, the type of an extended attribute cannot be obtained, and since RobinHood4 cannot guess it, this map is necessary to specify how each and every extended attribute should be recorded. This allows that extended attribute to be queried later.
```
xattrs_map:
    user.blob: int32
    user.toto: string
```

By default, the map isn't defined, and all extended attributes are recorded as binary data.

## Retention extension

There is one parameter available for the retention extension.

### Retention attribute

This parameter defines the extended attribute the extension should be looking for to get the retention date as set by the users.
```
RBH_RETENTION_XATTR: user.expires
```

By default, `user.expires` is used.

## General attributes

There are 2 general parameters usable in RobinHood4.

### Backends

This parameter defines a list of backends that can be specified in a URI. Each backend will be comprised of an extended plugin and additionnal information only that plugin can understand. For more information, check the [Backends](https://github.com/robinhood-suite/robinhood4/wiki/Major-concepts#backends) section.
```
backends:
    lustre-mpi:
        extends: posix
        iterator: mfu
        enrichers:
            - lustre
```

By default, no additional backend is defined.

### Aliases

This parameter defines a list of aliases that can be used in lieu of command line parameters and options.
For more information, check the [Alias](https://github.com/robinhood-suite/robinhood4/wiki/Advanced-usage#alias) section.
```
alias:
    blob: "-name blob -print '%A\n'"
```

By default, no alias is defined.