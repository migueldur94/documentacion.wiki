
### Distributed systems
> CQRS (Command and Query Responsibility Segregation)

The target of commands are alter information from tables and the querys are retrieve information from database.

### OOP

### Java
> Collections
* ArrayList: We use it when we are transport information, is important to know that if you know the size of the array, pass it by constructor Ejm: ArrayList list=new ArrayList<>(size);
* LinkedList: We use it when we are removing information is faster than ArrayList, thanks use insert by order.
* HaspMap: We use it when we need to group the information by key.

**Got it from:** https://www.baeldung.com/java-arraylist-vs-linkedlist-vs-hashmap

> Objects

* HashCode: Is the abstraction to get the identifier of the object.

> Semantice constructor: Many languages have an abstract constructor that doesn't allow verification of what is the message, for that is recommended to implement semantic constructor. 
Example: 
`
class Person {
	private long id;
	private String name;
	private String country;

	private Person(long id, String name, String country) {
		this.id = id;
		this.name = name;
		this.country = country;
	}

	public static Person createPersonFromColombia(long id, String name){
		ArgumentValidator.requiredValidate(name,"Name is required");

		return new Person(id,name,"CO");
	}
}
`
**Got it from:** ADN Ceiba Software

### Principles

**Got it from:** https://www.autentia.com/wp-content/uploads/libros/SoftwareDesign_PrincipiosyPatrones-Autentia.pdf

### Spring
> Spring Scopes
- singleton
- prototype
- request
- session
- application
- websocket

 https://www.baeldung.com/spring-bean-scopes


