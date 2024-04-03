
### Distributed systems
> CQRS (Command and Query Responsibility Segregation)

The target of commands is to alter information from tables and the queries retrieve data from the database.

### OOP
* Abstraction: When one object shares the same behavior and characteristics.
* Inheritance: When you can extend from another class.
* Encapsulation: This concept is applied when one object exposes the required information.
* Polymorphism: When the child can change the behavior of the father.

### Principles
**Single responsibility:** In some cases, the projects have a service in which there are many methods to implement different functionalities.

**Open and close:** When you have an application that has defined logic and you want to modify it, the best way is to allow other applications to extend the messages(methods, functions) and implement their logic

**Liskov Substitution Principle:** When you have a list (programs) of the type T, and this type T has a subtype S. If you have in the first position object one (o1) type S, and the second position object second (o2) type T, the application should allow setting object second on the first position.

_If for each object o1 of type S there is an object o2 of type T such that for all programs P defined in terms of T, the behavior of P is unchanged when o1 is substituted for o2 then S is a subtype of T._

**Interface Segregation Principle:** This principle helps you to separate the messages(methods, functions) on different interfaces and don't delegate all the responsibilities to one interface.

**Dependency Inversion Principle:** 

**Got it from** https://www.autentia.com/wp-content/uploads/libros/SoftwareDesign_PrincipiosyPatrones-Autentia.pdf

### Spring
> Spring Scopes
- singleton
- prototype
- request
- session
- application
- WebSocket

**Got it from** https://www.baeldung.com/spring-bean-scopes

> ConExpression

**Got it from** https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/support/CronExpression.html
