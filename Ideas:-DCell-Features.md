> Mentors: [@naimster](https://github.com/niamster), [@calonso](https://github.com/calonso)

---

#### Leader Election/Services

> **Type:** New Feature

The `zk` gem implements a (semi-)robust leader election protocol that works on top of Zookeeper. This can be leveraged to allow you to run the same `DCell` service on multiple nodes and have those services elect a leader that can be used for any behavior that requires coordination.

#### Gossip/Paxos

> **Type:** New Feature

We tried this before, but it didn't work out. We would love for someone to pick it up again! This would be an in-process replacement for Zookeeper in the above context like we had before, that could be used as an alternative in environments where Zookeeper is seen as an onerous dependency