The event store is where Cirqus saves and loads events. This means that this is your primary database, and everything else can be (re)created from this data.

Requirements for an event store are modest: It needs to be able to save an event batch (i.e. one or more events) atomically, and it needs to be able to guard two constraints: 1) (aggregate root ID, sequence number) for each event is unique, and 2) (global sequence number) for each event is unique.

While these are the most basic requirements, it's more fun to use an event store if it is capable of efficiently retrieving (preferably by streaming them) events 

* ordered by global sequence number from a specific global sequence number and on (this is what the views/projections will usually do)
* ordered by sequence number for a specific aggregate root ID and a specific sequence number and on (this is used to hydrate aggregate root instances for command processing and when inspected from views)

which all of the current event store implementations are perfectly capable of doing.

Currently, event store implementations exist for Microsoft SQL Server, MongoDB, PostgreSQL, and more. Generally, it doesn't matter which kind of database you store your events in - just pick one that is available to you and be sure that the database is backed up.