# Unable to load backend plugin

**Unable to load backend plugin: failed to load library 'librbh-XXX.so': librbh-XXX.so: cannot open shared object file: No such file or directory**

This issue occurs because RobinHood4 fails to `dlopen` the library corresponding to the requested backend. By default, when installed, the libraries are put in the `/usr/lib64` directory. So first, check the libraries are there. If they are not, then either they haven't been installed properly, and you might want to uninstall/reinstall the package, or they are located elsewhere. Locate where they are, and then either move them or add that location to the `LD_LIBRARY_PATH`. The libraries should now be detected properly.

# No suitable servers found

**Upsert failed: No suitable servers found (`serverSelectionTryOnce` set): [connection refused calling hello on 'localhost:27017']
Failed to set backend_info
rbh-sync: unhandled error: mongoc: No servers yet eligible for rescan**

This issue occurs because the MongoDB daemon isn't started. You can use the following commands to start it:
```
systemctl start mongod    # if you have access to systemctl
mongod --fork --logpath /var/log/mongod.log    # otherwise
```

If the daemon start fails, check the `/var/log/mongodb/mongod.log` or `/var/log/mongod.log` files, in which you will get the actual errors responsible for the daemon failure to start.