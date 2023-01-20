[[BaSe Software Architektur]]

provides the means to test backup conduction.

## Requirements

shall
- run a rsync daemon
- provide a nfs share
- provide a ssh interface
- output configuration files as interface with base-bcu (or its modules)

## Implementation
we use docker-compose to run a few containers