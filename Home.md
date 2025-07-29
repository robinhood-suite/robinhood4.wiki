RobinHood4
==========

Robinhood Policy Engine is a versatile suite of tools to manage contents of large storage systems. It maintains a replicate of storage system medatada in a database that can be queried at will. It makes it possible to schedule mass action on storage entries by defining attribute-based policies, provides fast 'find' enhanced clone, gives to administrators an overall view of storage system contents through its command line tools.
It supports any POSIX filesystem, implements advanced features for [Lustre](https://wiki.lustre.org/Main_Page) filesystems (list/purge files per OST or pool, read MDT changelogs...) and S3 (https://aws.amazon.com/s3/) .

Originally developped for HPC, it has been designed to be efficient for large systems with millions of entries and petabytes of data. But of course, you can take benefits of all its features for managing smaller systems, like '/tmp' filesystems of workstations.

This wiki here pertains to the version 4 of the suite, with version 3 being available at [RobinHood](https://github.com/cea-hpc/robinhood).

Robinhood is distributed under the GNU LGPL Licence.

## Main features
 - User/group usage accounting, including file size profiling.
 - Extra-fast 'find' clone.
 - Aware of Lustre OSTs and pools.


## General architecture

The RobinHood4 tool suite is articulated around 2 components: tools and plugins.

There are currently 7 tools available, with more being developed.  
<img width="441" height="271" alt="RBH4_architecture" src="https://github.com/user-attachments/assets/c1604494-900e-43da-90d5-08be317bb203" />

To refer to your system resources, all tools use at least one URI. Check the [[Major concepts]] section for more information about them.

## Resources
 - How to [install](https://github.com/robinhood-suite/robinhood4/wiki/Installation) RobinHood4 and setup the related tools
 - Get started with RobinHood4 using [simple examples](https://github.com/robinhood-suite/robinhood4/wiki/First-steps)
 - Learn more about each [[Tools]] and the [[Plugins and Extensions]] to use them with
<!-- 

 
 - Understand the Phobos' [configuration](https://github.com/phobos-storage/phobos/wiki/Configure-Phobos)
 - Check the [store commands](https://github.com/phobos-storage/phobos/wiki/Store-commands) and the [admin commands](https://github.com/phobos-storage/phobos/wiki/Admin-commands)
 - For a more [advanced usage](https://github.com/phobos-storage/phobos/wiki/Advanced-usage) of Phobos, including commands, concepts or configuration
 - If you have questions and need answers, check the [Troubleshoot](https://github.com/phobos-storage/phobos/wiki/Troubleshoot)
 - To get familiarized with Phobos and exercise yourself, check the [Examples and exercises](https://github.com/phobos-storage/phobos/wiki/Examples-and-exercises)
 - If you are a developer and want to start contributing to Phobos, see the [Developer Quickstart](https://github.com/phobos-storage/phobos/wiki/Developer-Quickstart)
 - For more information about where Phobos can be used and with which front-end, check the [Front-ends](https://github.com/phobos-storage/phobos/wiki/Front-ends)
 - Finally, check the [Roadmap](https://github.com/phobos-storage/phobos/wiki/Roadmap) section for information about our next development plans, but also, if you want to understand some of our design choices and plans, check the [doc](https://github.com/cea-hpc/phobos/tree/master/doc) directory in the source tree, which contains various documentation on the configuration format and design.
-->