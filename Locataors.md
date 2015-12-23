When using `ViewManagerEventDispatcher` as [[Event dispatcher]], all views get all events, once, and in the correct order.

This means that views managed by each `IViewManager` does not need to care about anything other than updating view instances from the events.

The first thing to think about when you model your views, is _how to partition the event stream_ - since the view manager gets all events from the global event stream, and it might be interested in having multiple view instances, it must partition the event stream somehow.

When you model a view, you implement the generic `IViewInstance<>` interface, closing it with the type of _view locator_ you want to use.

## View locator

The view locator is the thing that partitions the event stream, i.e. splits it into a number of logically separate streams. One natural way to do that is by aggregate root ID, which can be done with the built-in `InstancePerAggregateRootLocator` like this:

    public class MyView : IViewInstance<InstancePerAggregateRootLocator> { ... }

which will cause and instance of `MyView` to be created/updated for each aggregate root ID encountered as the events are streaming.

Another (pretty boring) built-in view locator is the `GlobalInstanceLocator`, which does not partition the event stream - it just passes the event stream to one single view instance, which then gets to handle all events.

## View locator responsibility

The way the event stream is partitioned, is by having the view locator return a "partition key" for each event. In fact, it's possible to return multiple keys as the view locator abstract method has the following signature:

    protected abstract IEnumerable<string> GetViewIds(IViewContext context, DomainEvent e);

So, as you can see, the view locator can return any number of IDs for each domain event. An an example on how this can be done, check out the implementation from `InstancePerAggregateRootLocator`:

    protected override IEnumerable<string> GetViewIds(IViewContext context, DomainEvent e)
    {
        return new[] {e.Meta[DomainEvent.MetadataKeys.AggregateRootId]};
    }

which causes the event stream to be partitioned by aggreagate root ID.