#### Celluloid "Turbo Mode" for JRuby

[Celluloid](http://celluloid.io) is an actor-based concurrent object framework (somewhat similar to Akka) written in pure Ruby. It presently uses Ruby Mutexes and ConditionVariables for synchronization. However, the JVM has many, many other options which could provide better performance.

Celluloid provides an `ActorSystem` abstraction for supporting multiple different platform-specific backends, and we'd love to have one specific to `jRuby`. The goal of this project would be to implement a Celluloid `ActorSystem` which is a better fit with JRuby.

Some options to consider:

* ***[LMAX Disruptor](http://lmax-exchange.github.io/disruptor/)***: Disruptor is a library which supports a number of different patterns for multithreaded execution. [Some work has already been done to implement Celluloid Mailboxes in terms of Disruptor](https://github.com/celluloid/celluloid/issues/342)

* ***[ArrayBlockingQueue]
(http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/ArrayBlockingQueue.html)***: These are fast, fixed-sized data structures built atop arrays.

* ***[LinkedTransferQueue](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/LinkedTransferQueue.html)***: Introduced in Java 7, LinkedTransferQueues are one of the most adaptable concurrency primitives available on the JVM today.

* ***[Fork/Join](http://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html)***: a framework introduced in Java 7 for abstracting multicore execution on the JVM

* ***[concurrent-ruby](https://github.com/ruby-concurrency/concurrent-ruby)***: a cross-Ruby VM library containing many high-performance concurrency primitives. Leveraging this existing work would mean Celluloid would not need a JRuby-specific backend, but rather could use faster concurrency primitives on JRuby when available, and fall back to slower (single-threaded) ones on MRI.