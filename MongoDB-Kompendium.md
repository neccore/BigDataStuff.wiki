# MongoDB

## Queries

## Installation

https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/

`[mongodb-org-3.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1`

**sudo yum install -y mongodb-org-3.0.7 mongodb-org-server-3.0.7 mongodb-org-shell-3.0.7 mongodb-org-mongos-3.0.7 mongodb-org-tools-3.0.7**

## Import / Export

## Backup and Restore

[Backup by Copying Underlying Data Files](https://docs.mongodb.org/manual/core/backups/#backup-with-file-copies)

* https://docs.mongodb.org/manual/tutorial/backup-with-filesystem-snapshots/
* https://docs.mongodb.org/manual/tutorial/backup-sharded-cluster-with-filesystem-snapshots/

[Backup with mongodump](https://docs.mongodb.org/manual/core/backups/)

* https://docs.mongodb.org/manual/tutorial/backup-and-restore-tools/
* https://docs.mongodb.org/manual/tutorial/backup-small-sharded-cluster-with-mongodump/
* https://docs.mongodb.org/manual/tutorial/backup-sharded-cluster-with-database-dumps/

[Restore Manual](https://docs.mongodb.org/manual/reference/program/mongorestore/)

## Monitoring

## Security

## Indexes

## Replication / Sharding