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