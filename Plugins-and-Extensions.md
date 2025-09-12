In this section we describe the different plugins available in RobinHood4, their categorization and extensions.

There are currently 5 plugins available for use in RobinHood4, with some having extensions:
 * POSIX
 * Mongo
 * S3
 * MPI File
 * Hestia (deprecated)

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

## Hestia

This plugin handles the Hestia object store, developped as part of the [IO-SEA European Project](https://exascale-projects.eu/project/io-sea/). It is a read-only plugin, and retrieves the following information for each entry:
 * statx information:
   * access time, creation time, change time, modification time:
     * seconds
   * size
 * name (also used as path)
 * tier
 * user attributes