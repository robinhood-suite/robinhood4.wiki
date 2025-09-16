There are a multiple solutions to improve the performance of RobinHood4 overall.

# MpiFileUtils (MFU)

The first and main one is to use mpiFileUtils for iterating over filesystems with `rbh-sync`. It will use MPI software to allow multiple processes on the same node or on distant nodes to properly communicate and iterate through the mount point given faster. To use MFU, you must use the `mpirun` command (check the [mpiFileUtils documentation](https://mpifileutils.readthedocs.io/en/latest/index.html) to know how to install it) before `rbh-sync`, and use an appropriate backend (by default, `posix-mpi` or `lustre-mpi`).
```
mpirun -np 16 rbh-sync rbh:lustre-mpi:/mnt/lustre rbh:mongo:blob
```
This command will create 16 processes that will iterate in parallel through the `/mnt/lustre` directory, retrieving POSIX and Lustre data for each and every one, and then synchronizing everything in the MongoDB database `blob`.

# Database sharding

The second solution is for the databases used to be sharded. It works mostly for the data synchronizing and query tools of RobinHood4 (`rbh-sync`, `rbh-fsevents`, `rbh-find` and `rbh-report`). The main example is with the MongoDB database, which provides significant upgrades to the performance of each tool when used with a sharded database. For more information about how to shard a MongoDB database, check their [documentation](https://www.mongodb.com/docs/manual/sharding/).

For RobinHood4, while you can shard a database over multiple nodes, we found out that sharding a database over multiple servers on the *same* node already gives a large performance improvement. Therefore, even if you have a single node available, trying to shard the MongoDB database on it may already be worth it.

# Database placement

As the database is heavily used for query tools, where it is in your system matters. Having it in a flash disk or NVMe specific directory greatly improve performances for reading. To set this, you can modify the MongoDB configuration file at `/etc/mongod.conf`:
```
storage:
  dbPath: /var/lib/mongo
```

# rbh-fsevents parallelisation 

The performances of `rbh-fsevents` can be greatly improved by using the `--nb-workers` option of the command. This will specify `rbh-fsevents` how many threads should be created for enrichment of fsevents read and insertion of these events in the mirror system.