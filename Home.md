### How can you isolate our cursors from intervening with the write operations?
`Snapshot()` method is used to isolate cursors from intervening with writes. This method negotiates the index and makes sure that **each query comes to any article only once**.

### How does MongoDB provide consistency?
MongoDB uses the **reader-writer locks**, allowing **simultaneous readers** to access any supply like a database or any collection. But always offers **private access to singles writes**.

### Transactions / Locking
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