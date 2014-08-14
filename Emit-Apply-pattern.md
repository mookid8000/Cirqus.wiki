_Don't know if this pattern has been described anywhere, but here goes..._

When you're working with event sourcing and a rich domain model centered around aggregate roots, you and your code needs to satisfy the following properties:

* Performing actions in the domain results in emitting one or more events
* Those events are collected _and is the only thing that is actually persisted_

and it follows from this that

* Your domain needs to be able to rebuild its state from events

because - as I said before - events are the only thing that is actually persisted.

### So how do we do that?

At the moment, we know of no better way than to use the Emit/Apply pattern. With this pattern, we ensure that the aforementioned properties hold, while still providing a _fairly tolerable(*)_ experience for the programmer.



(*) "Fairly tolerable" - these things can of course be discussed, and object-oriented purists might be put off by the need for writing frameworky methods inside of their domain models, but I say: **Chill down** - _all software is just a big hack, hack on hack on hack even_, and what seems unattractive to you might be an invaluable solver of business problem to others... so while you're moaning and grumbling, I'm off solving the next business problem with my hacks.