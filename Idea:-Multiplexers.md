## Implement a Multiplexer

> **Type:** New Feature

> **Mentor:** [@digitalextremist](https://github.com/digitalextremist)

Similarly to how `Celluloid::IO` provides a `Reactor` for evented I/O, `Celluloid` itself needs a "Reactor" for handling collections of blocking processes such as `Future.value` and `Condition.wait` ... this allows the calling thread to continue processing when *any* of the blocking processes are available for synchronous  operations to proceed.


Reference:
* https://github.com/celluloid/celluloid/issues/632
* https://github.com/celluloid/celluloid/issues/639