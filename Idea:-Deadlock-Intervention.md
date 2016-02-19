#### Deadlock Intervention

> Sequel to "Deadlock Detection" in `GSoC 2015` by [@dilumn](https://github.com/dilumn)

> **Type:** New Feature

> **Mentor:** [@digitalextremist](https://github.com/digitalextremist)

In systems with complex interaction between Actors, it is possible for deadlocks to occur. This is particularly true when using the `exclusive` feature to force in-order processing of messages.

In `GSoC 2015` a feature was added for finding and debugging these deadlocks, called `Deadlock Detection`. Now, using the `Deadlock Detection` from last year, go one step further and work out strategies for untangling deadlocked actors, such as:

* Terminating all deadlocked actors, freeing up the system to recover.
* Suspend certain actors, and let higher priority actors try to move on.
* Terminate low priority actors to give high priority actors an advantage.
* Detect interventions and help the actor system recover from terminations.