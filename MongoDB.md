Cirqus offers integration with MongoDB on several points.

## Event store

You can opt to use MongoDB as an event store. Cirqus will create the collection by itself if it doesn't already exist.

	var processor = CommandProcessor.With().EventStore(conf =>
		{
			conf.UseMongoDb("NameOfConnectionStringOrConnectionStringItself", "NameOfCollectionWhereEventsShouldGo");
		}).Create();

## Logging

MongoDB is also suited to be used as logging facility. Cirqus will then log all actions to MongoDB.
The log collection will contain entries with the following properties:

* level: _Debug_, _Info_, _Warn_ or _Error_
* text: what happened
* time: when it happened
* owner: what made it happen (either `CommandProcessor` or `ViewManagerEventDispatcher`)


