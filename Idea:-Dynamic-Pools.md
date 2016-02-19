#### Executing actors in a thread pool.

> **Type:** New Feature

> **Mentor:** [@benlangfeld](https://github.com/benlangfeld)

One thread per actor often results in a *lot* of threads. If your actors aren't very busy, you've got a *lot* of threads not doing anything.

If those actors were to be assigned to a dynamically sized thread pool, they could perhaps be more efficient about their thread usage if they're not so busy. This would hopefully reduce the amount of time the kernel spends juggling those threads across cores.