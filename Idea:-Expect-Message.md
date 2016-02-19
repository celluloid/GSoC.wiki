#### Asynchronous integration test kit, modeled after Akka.

> **Type:** New Feature

The current state of the art is to send messages, loop to check, then timeout or sleep, and then check stuff again. Instead, it would be great to provide an asynchronous expectations kit, ala `expectMsg` in Akka.

**Reference:**
* http://doc.akka.io/docs/akka/2.1.0/scala/testing.html