In this section we describe the different plugins available in RobinHood4, their categorization and extensions.

A `plugin` is a storage system responsible for reading or writing data, like an entry's creation date or its size.
It can also be extended with `extensions` to read/write additional information compared to the base plugin.

There are currently 5 plugins available for use in RobinHood4, with some having extensions:
 * POSIX
   * Lustre
   * Retention
 * Mongo
 * S3
 * MPI File
 * Hestia (deprecated)

<img width="780" height="414" alignment="center" alt="image" src="https://github.com/user-attachments/assets/1611111c-74a7-40f6-b7f2-0f0a1474006a" />


## POSIX

The POSIX plugin handles POSIX filesystems. It is a read-only plugin, and will retrieve the following information for each entry:           
 * For all entries:                                                                                     
   * statx information:                   
     * access time, creation time, change time, modify time:                    
       * seconds                                                                                
       * nanoseconds                                                            
     * block size                                                               
     * number of blocks                                                         
     * device and rdevices numbers:                                             
       * major                                                                  
       * minor                                                                  
     * group ID                                                                 
     * user ID                                                                  
     * inode number                                                             
     * mode and type                                                            
     * number of links                                                          
     * size                                                                     
   * name                                                                       
   * path from the mount point                                     
   * extended attributes                                                        
 * For symbolic links:                                                          
   * link's target
 * For directories:
   * number of children

### Lustre

The Lustre extension for POSIX aims to retrieve additional information specific to the [Lustre filesystem](https://www.lustre.org/).

They are:
 * For regular files:                                                           
   * HSM state if they have an HSM state                                         
   * HSM archive ID if they have an HSM state                                       
   * magic number                                                               
   * layout generation                                                          
 * For directories and regular files:                                           
   * MDT index                                                                  
 * For directories:                                                             
   * MDT count                                                                  
   * MDT index                                                                  
   * MDT hash type                                                              
   * MDT hash flags                                                             
 * For each entry that isn't a symbolic link:                                      
   * FID                                                                        
   * layout flags                                                               
   * mirror count for composite entries                                         
   * per component (composite entries have multiple components, non-composite
     have a single one):
     * stripe_count
     * stripe_size
     * pattern
     * component flags
     * pool
     * ost
     * if the file is composite, 3 more attributes:
       * mirror_id
       * begin
       * end

### Retention

The Retention extension for POSIX is focused on the retention feature of RobinHood4. It will retrieve the retention attribute set as an extended attribute on each entry, and calculate the expiration date associated with that entry. For more information, check out the [Retention](https://github.com/robinhood-suite/robinhood4/wiki/Tools#retention) section.

### Iterators

The POSIX plugin also has a special kind of extension: iterators. They are responsible for browsing the filesystem and providing the POSIX plugin with each entry found. The iterators otherwise do not interact with data whatsoever.

There are currently 2 iterators available: [FTS](https://man7.org/linux/man-pages/man3/fts_set.3.html) and [mpiFileUtils](https://mpifileutils.readthedocs.io/en/latest/index.html). FTS is available by default with RobinHood 4, and the mpiFileUtils iterator is available only if the following dependencies are available:
 * openmpi                                                                     
 * openmpi-devel                                                               
 * pmix                                                                        
 * bzip2-devel                                                                 
 * openssl-devel   

## Mongo

This plugin handles the connection to the database of choice for RobinHood4. It is a read/write plugin, and will simply read from the database specified in a `URI`. It won't add information to what is read.

## S3

This plugin handles the connection to an S3 object store. It is a read-only plugin, and retrieves the following information for each entry:
 * name
 * bucket
 * path (as `<bucket>/<name>`)
 * modification time
 * size
 * user attributes

## MPI File

This plugin handles the use of `.mpi` files which are files understood by the tools of the [mpiFileUtils suite](https://mpifileutils.readthedocs.io/en/latest/tools.html). It is a read/write plugin, but can only handle the following information for all entries:                                                             
 * statx information:                   
   * access time, change time, modify time:                    
     * seconds                                                                                
     * nanoseconds                                                                 
   * group ID                                                                 
   * user ID                                                                   
   * mode and type                                                            
   * number of links                                                          
   * size                                                                     
 * name                                                                       
 * path from the mount point         

## Hestia (deprecated)

This plugin handles the Hestia object store, developped as part of the [IO-SEA European Project](https://exascale-projects.eu/project/io-sea/). It is a read-only plugin, and retrieves the following information for each entry:
 * statx information:
   * access time, creation time, change time, modification time:
     * seconds
   * size
 * name (also used as path)
 * tier
 * user attributes