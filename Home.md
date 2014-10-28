_We apologize for the lack of content on the wiki - there will be proper documentation in here some time in the future, we promise!_

The following main areas should probably have documentation with explanation of concepts and stuff:

* [[Commands]]
* [[Aggregate roots]]
* [[Events]]
* [[Views]]

Moreover, the following application-level abstractions should have a page:

* [[Command]]
* [[AggregateRoot]]
* [[DomainEvent]]
* [[IEventStore]]
* [[IAggregateRootRepository]]
* [[IEventDispatcher]]

And then the following concrete types should be described:

* [[MsSqlEventStore]]
* [[MongoDbEventStore]]
* [[PostgreSqlEventStore]]
* [[DefaultAggregateRootRepository]]
* [[ViewManagerEventDispatcher]]
  * [[ViewLocator]]
  * [[MsSqlViewManager]]
  * [[MongoDbViewManager]]
  * [[EntityFrameworkViewManager]]
