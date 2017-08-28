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

> August 25 2017
  * The key to maximizing reuse lies in aticipating new requirements and changes to existing requirements. Those changes might involve class redefinition and reimplementation, client modification, and retesting.
  * Design patterns help a system can change in specific ways.
  * Here are common causesof redesign along with the design pattern(s) that address them:
    1. Create an object by specifying a class explicitly 
      - Specify a class name when you create an object commits you to a particular implementation instead of a particular interface. This commitment can complicate future changes.
      - `Abstract Factory`, `Factory Method`, `Prototype`
    2. Dependence on specific operations 
      - When you specify a particular operation, you commit to one way of satisfying a request. By avoiding hard-coded requests, you make it easier to change the way the request get satisfied.
      - `Chain of Responsibility`, `Command`
    3. Dependence on hardware and software platform 
      - External operating system interfaces or APIs are different on different hardware and software platforms. It's important therefore to design your system to limit its platform dependencies.
      - `Abstract Factory`, `Bridge`
    4. Dependence on object representations or implementations 
      - Clients that know how an objectis represented, stored, located or implementedmight need to be changed when object changes.
      - `Abstarct Factory`, `Bridge`, `Memento`, `Proxy`
    5. Algorithmic dependencies 
      - Objects that depend on an algorithm will have to change when the algorithm changes.
      - `Builder`, `Iterator`, `Strategy`, `Template Method`, `Visitor`
    6. Tight coupling 
      - Tight coupling leads to monolithic systems, where you can't change or remove a class without understandingand changing other classes.
      - `Abstract Factory`, `Bridge`, `Chain of Responsibility`, `Command`, `Facade`, `Mediator`, `Observer`
    7. Extending functionality by subclassing 
      - `Bridge`, `Chain of Responsibility`, `Composite`, `Decorator`, `Observer`, `Strategy`
    8. Inability to alter classes conveniently 
      - Sometimes you have to modify a class that any change would require modifying lots of existing subclasses.
      - `Adapter`, `Decorator`, `Visitor`
  * There are 3 broad classes of software: **Application programs**, **Toolkits** and **Frameworks**
    - *Application*: Internal resuse, maintainability and extension are high priorities. Internal reuse ensures that you don't design and implement any more than you have to. Design patterns that reduce dependencies can increase internal reuse. Design patterns also make an applicationmore maintainable when they're used to limit platform dependecies. Reduced coupling also enhances extensibility.
    - *Toolkits*: A toolkit is a set of related and reusable classes designed to provide useful and general-purpose functionality. Toolkits emphasize `code reuse`.
    - *Framework*: is a set of cooperating classes that make up a reusable design for a specific class of software. Framework dictates the architecture of your application. A framework predefines these designs so that you can concentrate on the specifics of your application. Framwork captures the design decisions that are common to its application domain. Framework emphasizes `design reuse`. Framework dictates the architecture of your application. A framework predefines these designs so that you can concentrate on the specifics of your application. Framwork captures the design decisions that are common to its application domain. Framework emphasizes `design reuse`.
  * Three major differences between `Framework` and `Design Pattern`:
    - Design patterns are more abstract than frameworks.
    - Design patterns are smaller architectural elements than frameworks.
    - Design patterns are less specialized than frameworks.
