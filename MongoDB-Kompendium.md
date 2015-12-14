# MongoDB

## Queries

## Installation

Installation on a centos system, see: https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/
```
[mongodb-org-2.6]
name=MongoDB 2.6 Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
gpgcheck=0
enabled=1
```

```sudo yum install -y mongodb-org-3.0.7 mongodb-org-server-3.0.7 mongodb-org-shell-3.0.7 mongodb-org-mongos-3.0.7 mongodb-org-tools-3.0.7```

## Import / Export

## Backup and Restore

[Backup by Copying Underlying Data Files](https://docs.mongodb.org/manual/core/backups/#backup-with-file-copies)

* https://docs.mongodb.org/manual/tutorial/backup-with-filesystem-snapshots/
* https://docs.mongodb.org/manual/tutorial/backup-sharded-cluster-with-filesystem-snapshots/

[Backup with mongodump](https://docs.mongodb.org/manual/core/backups/)

* https://docs.mongodb.org/manual/tutorial/backup-and-restore-tools/
  mongodump does not locks the DB
* https://docs.mongodb.org/manual/tutorial/backup-small-sharded-cluster-with-mongodump/
* https://docs.mongodb.org/manual/tutorial/backup-sharded-cluster-with-database-dumps/

[Restore Manual](https://docs.mongodb.org/manual/reference/program/mongorestore/)

mongorestore $dump_dir

## Monitoring

## Security

Connect to Authentication secured MongoDB

```mongo --port 27017 -u "myUserAdmin" -p "abc123" --authenticationDatabase "admin"```

Create Users

```
use admin
db.createUser(
  {
    user: "myUserAdmin",
    pwd: "abc123",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
```

Create Roles

```
db.createRole(
   {
     role: "mongostatRole",
     privileges: [
       { resource: { cluster: true }, actions: [ "serverStatus" ] }
     ],
     roles: []
   }
)
```
## Indexes

## Replication / Sharding