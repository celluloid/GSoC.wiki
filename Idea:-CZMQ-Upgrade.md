## Implement `CZMQ` in `Celluloid::ZMQ`, replacing `ffi-rzmq`.

> **Type:** Refactoring

The `Celluloid::ZMQ` library depends on `ffi-rzmq` which has us stuck at version `~> 3` of `ZeroMQ`, because higher versions have new bindings.

There are several implementations of what's called `CZMQ` which behave differently, and have new bindings. Select a new set of bindings and refactor `Celluloid::ZMQ` to use them.
