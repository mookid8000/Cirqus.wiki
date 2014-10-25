When you want to create a new type of aggregate root, you must create a class that inherits from Cirqus' `AggregateRoot` class - e.g. like so:

    public class TodoList : AggregateRoot {
    }

The base class will bring a couple of things with it, most notably an `Id` property (which will be automatically set for you when your aggregate root has been loaded), and an `Emit` method that can be used to emit events from within the aggregate root.