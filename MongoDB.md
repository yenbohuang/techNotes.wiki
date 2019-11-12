# Useful Clients

* umongo
* robomongo
* MongoVUE

## MongoVUE

* Empty collections can not be cloned to another database

## MonjaDB (Eclipse plugin)

* Do not query non-existed collection, or a new collection will be created accidentally

# Mongo DB Installation

## Ubuntu

```
    sudo apt-get install mongodb
```

|Files|Location|
|-----|--------|
|Configuration File|`/etc/mongodb.conf`|
|Log File|`/var/log/mongodb`|
|Repository|`/var/lib/mongodb`|

# Server commands on Ubuntu

## Start/Stop/Reload

```
sudo /etc/init.d/mongodb {start|stop|force-stop|restart|force-reload|status}
```

# Configuration on Ubuntu

## Bind IP

Change "bind_ip" in `/etc/mongodb.conf` for remote access. The default binding is "127.0.0.1" (local access).

<http://docs.mongodb.org/manual/administration/configuration/>

# General Mongo DB Shell Method Notes

## Create Index

Single index

```
db.yourCollection.createIndex( { columnA: 1 } )
```

Compound index

```
db.yourCollection.createIndex( { columnA: 1, columnB: -1 } )
```

Unique index

```
db.yourCollection.createIndex( { columnA: 1 }, {unique: true} )
```