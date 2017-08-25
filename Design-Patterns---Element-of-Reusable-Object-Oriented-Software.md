> August 24 2017
  * **Delegation** is a way of making composition as powerful for reuse as inheritance. In delegation, two objects are involved in handling a request: *receiving object* delegates operations to its *delegate*. To achieve the same effect like *inheritance*, the receiver passes itself to the delegate to let the delegated operation refer to the receiver.
  * The main advantage of delegation is that it makes it easy to compose behaviors at run-time and to change the way they're composed.
  * A disadvantage of *delegation* that it shares with other techniques is: `Dynamic, highly parameterized software is harder to understand than more static software.`
  * **Parameterized types** (Template in C++) gives us a third way (class inheritance, object composition) to compose behaviors in object-oriented systems.
  * The **compile-time structure** is frozen at compile-time, it consists of classes in fixed inheritance relationships.
  * The **run-time structure** consists of rapidly changing of networks of communicating objects.
  * They're largely independent.
  * **Aggregation** implies that one object having or being a part of another object. Aggregator and aggregatee have identical lifetimes.
  * **Acquaintance** is weaker relationship and suggests much looser coupling between objects.
  * Ultimately, acquaintance and aggregation are defined more by intent than by explicit language mechanism.
