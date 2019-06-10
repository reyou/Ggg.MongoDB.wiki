### transactions/locking

MongoDB **does not use conventional (ordinary) locking** with reduction, as it is planned to be **light, high-speed and knowable** in its presentation. It can be considered as parallel to the MySQL MyISAM auto entrust sculpt. With simplest business sustain, performance is enhanced, particularly in a structure with numerous servers.

### Inserting a document
```
db.collection.insert (document)
```

### Drop collection
```
db.collection.drop();
```

### Create collection
```
db.createCollection(name, options);
```

### How can you see the connection used by Mongos?

```
db.runCommand( { "connPoolStats" : 1 } )
```