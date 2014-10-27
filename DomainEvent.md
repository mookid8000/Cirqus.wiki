When you want to model some kind of persistent state in an event-sourced system, you'll need events.

With Cirqus, events are derived off of the `DomainEvent` base class, and you'll most likely want to use the generic `DomainEvent<TAggregateRoot>`, which - as the type parameter name indicates - is tied to a specific aggregate root type, which will be the only one allowed to emit that particular event type.

We could for example model a `BulletAdded` event that belongs to a `TodoList` like this:

    public class BulletAdded : DomainEvent<TodoList> {
        public string Text { get; set; }
    }

The `DomainEvent` base class brings with it a `Meta` collection, which is a collection of key/value pairs. When an event is emitted, Cirqus will automatically populate the collection with the type and the ID of the aggregate root that emitted the event, the current UTC time, and other things.