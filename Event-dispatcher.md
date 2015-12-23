The event dispatcher is the bridge between the _command processing system_ and the _event processing system_. When Cirqus has successfully processed a command and persisted the resulting events in the event store, it dispatches the emitted events to the current `IEventDispatcher`.

By default, Cirqus is using the [`NullEventDispatcher`](https://github.com/d60/Cirqus/blob/master/d60.Cirqus/Views/NullEventDispatcher.cs), which implies that events go nowhere after they have been saved.

You can easily dispatch events somewhere else by using the `.EventDispatcher` part of the configuration API, e.g. to a "view manager event dispatcher" (an event dispatcher that manages views) like this:

    CommandProcessor.With()
        .(...)
        .EventDispatcher(e => {
            e.UseViewManagerEventDispatcher(views);
        })
        .Create();

See also [[ViewManagerEventDispatcher]]
where `views` is an `IViewManager[]`. Currently, `IViewManager` implementations exist for SQL Server, MongoDB, and more.

You can read more about the view manager event dispatcher here: [[ViewManagerEventDispatcher]].