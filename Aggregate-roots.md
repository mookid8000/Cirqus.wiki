An aggregate root is an important kind of object that can work independently of other objects. It may contain other objects, and those contained objects are _owned_ by the root. The root and everything it contains is called an _aggregate_.

All interaction with the aggregate _goes through the aggregate root_, thus allowing the root to function as a facade to whatever is going on beneath it, providing a nice encapsulated way of modeling things.

This way, an aggregate can & must function as a _consistency barrier_, making sure that _its integrity is sustained i.e. its invariants are preserved_.

Creating an aggregate root with Cirqus is easy - you just create a class that inherits from `AggregateRoot`, like so:

    public class MyRoot : AggregateRoot
    {
    }

The `AggregateRoot` base class will bring a couple of useful things with it:

* An `Id` property - since all aggregate roots must be uniquely addressable, they will have a globally unique ID. The ID is a `string` which enables you to come up with suitable ID schemes for various types, like e.g. `"customer/324"` and `"case/ab678"`.
* An `Emit` method - the root must only change itself by using the [[Emit Apply Pattern]], and to do that the root must use the `Emit` method.

and then, internally, it keeps track of some stuff regarding events and sequence numbers.

### How do I create an instance?

You create a new aggregate root instance either by calling `Create<ThatRoot>("an ID")` on the `ICommandContext` handed to you in a `Command` or an `ExecutableCommand`, simply by executing a `Command<ThatRoot>` (which will create/update as needed), or, finally, you can create an instance from within another aggregate root by calling `Create<ThatOtherRoot>("another ID")` on the `AggregateRoot` base class.

For example like this in an `ExecutableCommand`:

    public class CreateNewRoot : ExecutableCommand
    {
        public string RootId { get; set; }

        public override void Execute(ICommandContext context)
        {
            context.Create<Root>(RootId); //< throws if the root already exists!
        }
    }

but it should be noted that the root is _considered as existent if it has emitted an event_ - this also means that, in this case, the only way that the `context.Create` call will actually have an effect, is when the `Created` method of the aggregate root has been overridden to emit an event.