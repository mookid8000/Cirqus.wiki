Cirqus offers integration with MongoDB on several points.

## Installation

To start using any of the components below, install [the nuget package](https://www.nuget.org/packages/d60.Cirqus.MongoDb).

	Install-Package d60.Cirqus.MongoDb 

## Event store

You can opt to use MongoDB as an event store. Cirqus will create the collection by itself if it doesn't already exist.
```C#
	var processor = CommandProcessor.With().EventStore(conf =>
		{
			conf.UseMongoDb("NameOfConnectionStringOrConnectionStringItself", "NameOfCollectionWhereEventsShouldGo");
		}).Create();
```
## Logging

MongoDB is also suited to be used as logging facility. Cirqus will then log all actions to MongoDB.
The log collection will contain entries with the following properties:

* level: _Debug_, _Info_, _Warn_ or _Error_
* text: what happened
* time: when it happened
* owner: what made it happen (either `CommandProcessor` or `ViewManagerEventDispatcher`)

```C#
    var processor = CommandProcessor.With().....Logging(conf =>
    {
        conf.UseMongoDb("ConnectionString", "LogCollectionName");
    }).Create();
```

## View manager

You can use the `MongoDbViewManager` to persist a view in MongoDb. You can create one with a connection string or with a `MongoDbDatabase` object.
```C#
	var mongoDbMyViewManager = new MongoDbViewManager<MyView>("MongoDbConnectionString");
```