# Prerequisites

We will detail here the most basic usage of RobinHood4, using a POSIX filesystem and a database.
Other storage systems and databases are usable, and are explained in the [[Plugins and Extensions]] section, but we will focus on POSIX/database usage for now.

## Database

The main database used by RobinHood4 currently is the [MongoDB database](https://www.mongodb.com/).
The suite has been tested for MongoDB 4.2.3 up to 8.0.

You can check how to install the database over at [MongoDB installation](https://www.mongodb.com/docs/manual/installation/).

## Database setup

Once the database is installed, you can start the associated `mongod` daemon using:
```
$ systemctl start mongod
```

To verify the database is accessible, use the `mongo` or `mongosh` command and you should see the following:
```
$ mongo
MongoDB shell version v4.2.3
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("444eff0b-04c9-4639-b58e-5d7703d49bf2") }
MongoDB server version: 4.2.3
Welcome to the MongoDB shell.
For interactive help, type "help".
For more comprehensive documentation, see
	http://docs.mongodb.org/
Questions? Try the support group
	http://groups.google.com/group/mongodb-user
```

In case of errors, you may see the following:
```
MongoDB shell version v4.2.3
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
2025-07-22T12:27:14.723+0000 E  QUERY    [js] Error: couldn't connect to server 127.0.0.1:27017, connection attempt failed: SocketException: Error connecting to 127.0.0.1:27017 :: caused by :: Connection refused :
connect@src/mongo/shell/mongo.js:341:17
@(connect):2:6
2025-07-22T12:27:14.724+0000 F  -        [main] exception: connect failed
2025-07-22T12:27:14.724+0000 E  -        [main] exiting with code 1
```

In that case, check the MongoDB daemon log file, located by default at `/var/log/mongodb/mongod.log`.

# RobinHood4 Installation

To install RobinHood4, there are two ways, depending on the platform.

## RHEL8.8 and RHEL9.4

RobinHood4 has been mainly tested for these two platforms, and the RPMs can be downloaded on the [Ocean repository](https://ocean.eupex.eu).

With the RPM, simply do a:
```
dnf install robinhood4*
```

## Other platforms

For other platforms, you will have to compile the sources and install them directly, or generate the RPM and install it.
To do this, check the [[Developer Quickstart]] to know the dependencies to retrieve and commands to execute.

However, RobinHood4 has only been tested and used for RHEL8.8 and 9.4 platforms, so you may have to modify the configuration and packages.

# Initialization

For a basic usage of RobinHood4, the default configuration and installation will work perfectly fine, and you are ready for your [[First Steps]] with RobinHood4! 

But if you want more fine tuning and advanced usage, go to the [[Configuration]] and [[Advanced usage]] sections instead.

