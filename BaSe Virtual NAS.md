[[BaSe Software]]

provides the means to test backup conduction. Are more comprehensive documentation is here [[BaSe Virtual NAS Docker.canvas]], you'll need obsidian to view this, I gues

Basically it provides the following interfaces
- rsync daemon reachable over some port (default = 1234)
- nfs share
- ssh interface
- outputs a set of configuration files that can be used with the [[BaSe BCU]]

## Implementation
we use docker-compose to run a few containers
- [[BaSe Virtual NAS Docker sshd]]
- [[BaSe Virtual NAS nginx]]
- [[BaSe Virtual NAS Docker NFSD]]
- [[BaSe Virtual NAS Docker testfile_generator]]