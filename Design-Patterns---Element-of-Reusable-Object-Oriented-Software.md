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
  * The key to maximizing reuse lies in anticipating new requirements and changes to existing requirements. Those changes might involve class redefinition and reimplementation, client modification, and retesting.
  * Design patterns help a system can change in specific ways.
  * Here are common causes of redesign along with the design pattern(s) that address them:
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
      - Clients that know how an object is represented, stored, located or implemented might need to be changed when object changes.
      - `Abstract Factory`, `Bridge`, `Memento`, `Proxy`
    5. Algorithmic dependencies 
      - Objects that depend on an algorithm will have to change when the algorithm changes.
      - `Builder`, `Iterator`, `Strategy`, `Template Method`, `Visitor`
    6. Tight coupling 
      - Tight coupling leads to monolithic systems, where you can't change or remove a class without understanding and changing other classes.
      - `Abstract Factory`, `Bridge`, `Chain of Responsibility`, `Command`, `Facade`, `Mediator`, `Observer`
    7. Extending functionality by subclassing 
      - `Bridge`, `Chain of Responsibility`, `Composite`, `Decorator`, `Observer`, `Strategy`
    8. Inability to alter classes conveniently 
      - Sometimes you have to modify a class that any change would require modifying lots of existing subclasses.
      - `Adapter`, `Decorator`, `Visitor`
  * There are 3 broad classes of software: **Application programs**, **Toolkits** and **Frameworks**
    - *Application*: Internal reuse, maintainability and extension are high priorities. Internal reuse ensures that you don't design and implement any more than you have to. Design patterns that reduce dependencies can increase internal reuse. Design patterns also make an application more maintainable when they're used to limit platform dependencies. Reduced coupling also enhances extensibility.
    - *Toolkits*: A toolkit is a set of related and reusable classes designed to provide useful and general-purpose functionality. Toolkits emphasize `code reuse`.
    - *Framework*: is a set of cooperating classes that make up a reusable design for a specific class of software. Framework dictates the architecture of your application. A framework predefines these designs so that you can concentrate on the specifics of your application. Framework captures the design decisions that are common to its application domain. Framework emphasizes `design reuse`. Framework dictates the architecture of your application. A framework predefines these designs so that you can concentrate on the specifics of your application. Framework captures the design decisions that are common to its application domain. Framework emphasizes `design reuse`.
  * Three major differences between `Framework` and `Design Pattern`:
    - Design patterns are more abstract than frameworks.
    - Design patterns are smaller architectural elements than frameworks.
    - Design patterns are less specialized than frameworks.

> August 28 2017
  * There are several approaches to finding the designs pattern that's right for the problem:
    1. **Consider how design patterns solve the design problem**: Design patterns help you find appropriate objects, determine object granularity, specify object interfaces, and several other ways to solve design problems.
    2. **Scan Intent sections**: Read through each pattern's intent to find one or more that sound relevant to the problem (Section 1.4 - page 18) and use classification scheme presented in the table 1.1 - page 21 to narrow the search.
    3. **Study how patterns interrelate**: Figure 1.1 - page 23 shows relationships between design patterns. Studying design patterns relationship can help direct you to the right pattern or group of patterns.
    4. **Study patterns of like purpose**: Each chapter starts off with introductory which gives you insight into the similarities and differences between patterns of like purpose.
    5. **Examine a cause of redesign**: Loot at the causes of redesign, then look at the patterns that help you avoid causes of redesign.
    6. **Consider what should be variable in your design**: Consider what you can change without redesign. The focus here is on `encapsulating the concept that varies without redesign`. Take a look at table 1.2 - page 43 to have a picture about what can vary independently on each design pattern.
  * Here is a `step-by-step` approach to apply a design pattern effectively:
    1. **Read the pattern once through for an overview**: Pay attention to Applicability and Consequences sections to ensure the pattern is right for your problem.  
    2. **Go back and study Structure, Participants, and Collaborations sections**: Make sure you understand the classes, objects in the pattern and how they relate to one another.
    3. **Look at the Sample Code section to see a concrete example of the pattern in code**: Study the code helps you learn how to implement the pattern.
    4. **Choose names for pattern participants that are meaningful to the application context**: It's useful to incorporate the participant name into the name that appears in the application.
    5. **Define classes**: Declare interfaces, establish inheritance relationships, and define the instance variables that represent data and object references.
    6. **Define application-specific names for operations in the pattern**: Use the responsibilities and collaborations associated with each operation as a guide. Also be consistent in your naming convention.
    7. **Implement the operations to carry out the responsibilities and collaborations in the pattern**: The Implementation section offers hint to guide you in the implementation, the Sample Code can help you as well.
  * Design patterns should not be applied indiscriminately. Often they achieve flexibility and variability by introducing additional levels of indirection, and that can complicate a design a design and/or cost you some performance.
  * Consequences sections are most helpful when evaluating a pattern's benefits and liabilities.
