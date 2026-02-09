This page recapitulates our plan for the future of RobinHood4, in order of implementation:

| Project  | Description  | Status  |
|---|---|---|
| rbh-fsevents parallelization | Parallelize fsevents enrichment and insertion in the mirror system | done |
| rbh-undelete | Recreate deleted inodes from their archived content | done |
| SQLite plugin | New plugin for smaller scale database | done |
| Project ID support | Support project ID and project-related data | done |
| rbh-gc | Deletion of obsolete entries from the mirror system | done |
| Complete filter support | Implement all remaining GNU-find and Lustre filters | ongoing |
| Error logging | Full logging of errors and proper reporting | not started |
| Metrology | Statistics reporting during and post execution | not started |
| Accounting | Provide account-specific reports | not started |
| Userland | Provide access to the main database through an authenticated server | design done |
| SELinux extension | Proper recording of SELinux attributes and associated filters | not started |
| Policy Engine | Monitor the mirror system and automatically execute policies | ongoing |