You can obtain a decent amount of information using Cirqus' logging facilities. Built-in loggers can log to the `Console` or to `Debug` (output window) and you can also set up [[MongoDB]] for logging. The first two require you to define the minimum logging level of actions that have to be logged. It's quite easy, however, to create your own logger.

## Configuration

The logger is configured in the command processor and is used globally throughout the application.

    var processor = CommandProcessor.With().....Logging(conf =>
    {
        conf.UseConsole(Logger.Level.Info);
    }).Create();

## Logging levels

### Debug

Debug logging is used for fairly detailed and verbose logging, like e.g. logging what's going on inside loops, etc. You will often turn OFF debug logging in production.

### Info

Info logging is used for useful information, not too verbose, and is meant to be turned on also for production environments.

### Warn

Warn logging is used to notify you of things that could potentially be an error, like e.g. an exception while trying to load events to dispatch to views, etc. It will be used in cases where the system can recover if the error is transient in nature.

### Error

Error logging is used in rare cases where some really unexpected condition has happened, like e.g. a background timer fired and wanted to trim an in-mem cache but then an exception occurred (which will most likely be some kind of logic error).

## Custom logger

To create your own logger, create a class that implements `Logger` and another class that implements `CirqusLoggerFactory`.

This is the factory for the `DebugLogger`:

    public class DebugLoggerFactory: CirqusLoggerFactory
    {
        readonly Logger.Level _minLevel;

        public DebugLoggerFactory(Logger.Level minLevel = Logger.Level.Debug)
        {
            _minLevel = minLevel;
        }

        public override Logger GetLogger(Type ownerType)
        {
            return new DebugLogger(ownerType, _minLevel);
        }
    }

As you can see, there isn't much to it. The `Logger` itself are just a few methods per log level.

To configure the custom logger in the command processor, use the `Use` method.

	var processor = CommandProcessor.With()....Logging(conf =>
		{
			conf.Use(new MyCustomLoggerFactory(Logger.Level.Info))
		}).Create();