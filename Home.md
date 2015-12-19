# Cirqus

> We apologize for the lack of content on the wiki - there will be proper documentation in here some time in the future, we promise!

Cirqus by [d60](http://www.d60.dk/) is a simple but powerful event sourcing and CQRS framework for .NET. It handles all aspects of [CQRS](http://martinfowler.com/bliki/CQRS.html) and is the ideal tool for [domain driven design](http://dddcommunity.org/learning-ddd/what_is_ddd/).

Install the nuget package [d60.Cirqus](https://www.nuget.org/packages/d60.Cirqus/) and check out our [[Getting started]] page or select one of the pages to get in-depth guidance on a specific topic.

    Install-Package d60.Cirqus

## Old wiki pages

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

* [[ViewManagerEventDispatcher]]
  * [[ViewLocator]]

## New wiki pages

### Basic concepts

* [[Getting started]]
* [[Configuration]]
* [[Aggregate roots]]
* [[Events]]
* [[Emit Apply Pattern]]
* [[Commands]]
  * [[Command Processor]]
* [[Views]]
  * [[Locators]]
  * [[View managers]]

### Advanced concepts

* [[Event stores]]
* [[Event dispatcher]]
* [[Repositories]]
* [[Caching]] (snapshots)

### Integrations

* [[Azure Service Bus]]
* [[TypeScript]]

#### Event stores

* [[MongoDB]]
* [[SQLite]]

#### View managers

* [[Entity Framework]]
* [[MongoDB]]
* [[Hybrid DB]]

#### Logging

* [[NLog]]
* [[Serilog]]
* [[MongoDB]]

## Getting help and more documentation

Are you stuck, think you found a bug, do you have some feature requests? Create an [issue](https://github.com/d60/Cirqus/issues) on GitHub or ask a question on StackOverflow with the tag [cirqus](http://stackoverflow.com/questions/tagged/cirqus).
