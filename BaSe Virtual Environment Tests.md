[[BaSe Virtual Backup Environment]]

Conventions:
- transfer protocols (like nfs, ssh) won't be parametrized here

## [[BaSe Virtual NAS|Virtual NAS]]
this page is used as a brainstorming help. Don't rely on its completeness
| Test Case                                       | Procecure                               | Acceptance Criterium                                                        |
| ----------------------------------------------- | --------------------------------------- | --------------------------------------------------------------------------- |
| docker                                          | start containers                        | containers start up                                                         |
| All services reachable under IP  (3 unit tests) | ping all ports (ssh, rsyncd, nfs)       | all answer                                                                  |
| NFS share can be mounted, files can be reached  | mount nfs share                         | all specified files are there. This implicitly tests the testfile_generator |
| RSYNC share can be reached                      | issue the rsync command in "probe mode" | all backup source show up                                                   |
| RSYNC synchronization                           | synchronize files                       | all files are there                                                         |
| SSH login                                       | login to VNAS via ssh                   | login works, ls "backupsource" works                                        |
|                                                 |                                         |                                                                             |

## [[BaSe Virtual HDD|Virtual HDD]]
called vhd in the following
| Test Case          | Procecure       | Acceptance Criterium               |
| ------------------ | --------------- | ---------------------------------- |
| vhd file present   | check if exists | exists                             |
| vhd mountable      | mount           | mount works, subdirectory shows up |

## [[BaSe Virtual Backup Environment|Virtual Backup Environment]]
after virtual NAS and Virtual HDD have been proved to work correctly (hopefully!), the following tests will be quite high-level
| Test Case    | Procecure                                              | Acceptance Criterium                          |
| ------------ | ------------------------------------------------------ | --------------------------------------------- |
| config files | call create                                            | all config files have the correct values      |
| creation     | call create and have source and target files generated | files are created as specified                |
| teardown     | use with context manager                               | make sure afterwards everything is cleaned up |
| virtual hdd  | mount                                                  | mount works, subdirectory shows up            |


