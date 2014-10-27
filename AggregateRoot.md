When you want to create a new type of aggregate root, you must create a class that inherits from Cirqus' `AggregateRoot` class - e.g. like so:

    public class TodoList : AggregateRoot {
    }

The base class will bring a couple of things with it, most notably an `Id` property (which will be automatically set for you when your aggregate root has been loaded), and an `Emit` method that can be used to emit events from within the aggregate root.

When you have created one or more domain event types that are to be emitted from an aggregate root, you must indicate this fact by implementing `IEmit<TDomainEvent>` for each event type, which in turn requires that you implement the corresponding `Apply(TDomainEvent)` - e.g. like so:

    public class TodoList : AggregateRoot, IEmit<BulletAdded> {
        public void Apply(BulletAdded e) { }
    }

allowing the root to implement logic in the `Apply` method that makes its state reflect the fact that the `BulletAdded` event has occurred.

Let's finish the `TodoList`'s bullet adding capabilities by adding a public method for a command to call and top it all off with the [[Emit/Apply Pattern]]:

    public class TodoList : AggregateRoot, IEmit<BulletAdded> {
        readonly List<Bullet> _bullets = new List<Bullet>();

        public void AddBullet(string text) {
            Emit(new BulletAdded { Text = text });
        }

        public void Apply(BulletAdded e) {
            _bullets.Add(new Bullet { Text = e.Text });
        }
    }

This might seem like a lot to ask for being able to add one single bullet, but remember that Cirqus will then be able to take care of persisting all of your application's state, driving both a rich domain model and an infinite number of projections off of events, handling everything around concurrency and transactions etc.

Pretty neat, actually :)