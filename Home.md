The following ramblings are for the next version of Rekord.

- Session = keeps track of live data, once an instance is no longer referenced by a session, stop live
- Transaction = collection of operations to perform at once in commit or rollback
- Atomic = similar to transaction except it needs to be done in one function and can be called multiple times if the underlying data changes
- Local/Cache = stores pending changes and caches models
- Store = remotely stores values
- Shard/Scale = Given a model, which store(s) should
- View/Projection = which fields and relationships to load
- Query = has search & pagination parameters and results. can be live.
- Stream = a query which defines a live sequential stream that can have new records added, and more can be added to past
- Source/StoreFactory = 

```typescript
session.load(new Task(), ids, store)
session.save(task)
```