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