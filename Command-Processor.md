The _Command Processor_ is what makes Cirqus work. It contains all the settings and essential components of Cirqus. As you could guess, the command processor processes commands. Like so:

    var result = processor.ProcessCommand(new MyCommand(someArguments));
    bool success = result.EventsWereEmitted;

## Components

### Event Store

The event store stores and retrieves the events. Cirqus offers integrations with several kinds of persistence: SQL Server, MongoDB... You can choose where you want to store your events.

See [[Event store]] for examples and details.

### Logging and profiling

Cirqus has some options that lets you log all of its actions. It also allows you to profile the hydration of [[Aggregate roots]]. Take a look at [[Logging and profiling]] to learn how to configure them.