A command is a simple concept: It is an object that describes an operation to perform, along with any parameters needed to perform that particular operation.

An example could be this "Do whatever"-command:

    var command = {
        what: "Do whatever",
        params: {
            a: 23,
            b: [1, 2, 3],
            c: "w00t"
        }
    }

which is a command that happens to be represented as JSON.

When we want to model commands with C#, we can take advantage of the fact that we're in a [class-oriented language](http://en.wikipedia.org/wiki/Class-based_programming), where it is common to describe classes of stuff with... classes!

Therefore, in C# we might model the "Do whatever"-command with a `DoWhatever` class like this (taking full advantage of types to constrain how the command can be instantiated):

    public class DoWhatever
    {
        public int A { get; set; }
        public int[] B { get; set; }
        public string C { get; set; }
    }

and in order to represent the JSON command shown above, we might instantiate it like this:

    var command = new DoWhatever {
        A = 23,
        B = new[] { 1, 2, 3 },
        C = "w00t"
    };

This is basically what there is to the "command" concept.

### How is that useful?

Commands are basically a chunk of data that represents a function call, but the chunk of data has the advantage that it can be serialized, saved, and transferred back and forth between processes, etc.

### Commands with Cirqus

It's easy to create a command with Cirqus - just create a class derived off of the abstract `ExecutableCommand` class:

    public class DoWhatever : ExecutableCommand
    {
        public int A { get; set; }
        public int[] B { get; set; }
        public string C { get; set; }

        public override void Execute(ICommandContext context)
        {
            // do stuff in here
        }
    }

As you can see, you'll be forced to implement the abstract `Execute` method when you create a new command - this is where you'll put some code that is executed when the command is processed.

In the `Execute` method, you have access to an `ICommandContext` which can be used to `Load` an aggregate root, i.e. like so:

    var root = context.Load<SomeRoot>(aggregateRootId);

When you do this via the command context, an aggregate root instance will be handed to you - either one that has been "hydrated" by applying all of the previously emitted events, or a freshly created instance.