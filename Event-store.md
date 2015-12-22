The event store is a key part of Cirqus. It is configured with the [[Command Processor]].

## File example

    var processor = CommandProcessor.With().EventStore(conf =>
    {
        conf.UseFiles("/path/to/event/store/location/");
    }).Create();

## SQL Server example

    var processor = CommandProcessor.With().EventStore(conf =>
    {
        conf.UseSqlServer("NameOfConnectionStringOrConnectionStringItself", "NameOfTableWhereEventsShouldGo");
    }).Create();

Cirqus will create the events table (unless you supply `false` as the last parameter), so make sure the database user has the right to create new tables.

## MongoDB example

    var processor = CommandProcessor.With().EventStore(conf =>
    {
        conf.UseMongoDb("NameOfConnectionStringOrConnectionStringItselfOrDatabaseObject", "NameOfCollectionWhereEventsShouldGo");
    }).Create();