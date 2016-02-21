#### Implement Actor Supervision Models

> **Type:** New Feature

> **Mentor:** [@digitalextremist](https://github.com/digitalextremist)

Take the combined ideas of Erlang and Akka and synthesize supervision models for Celluloid.

Several large issues have been raised with the flexibility of supervision and pooling. The goal would be to have a solid solution for system and user level actors within Celluloid.

**Reference:**
* https://github.com/celluloid/celluloid-supervision/issues/17
* http://erlang.org/doc/design_principles/sup_princ.html
* Notice the `Restart Strategies` discussed:
  * `one_for_one`
  * `one_for_all`
  * `rest_for_one`
  * `simple_one_for_one`