### Concepts
> Collections
* ArrayList: We use it when we are transporting information, is important to know that if you know the size of the array, pass it by constructor Ejm: ArrayList list=new ArrayList<>(size);
* LinkedList: We use it when we are removing information is faster than ArrayList, thanks use insert by order.
* HaspMap: We use it when we need to group the information by key.

**Got it from:** https://www.baeldung.com/java-arraylist-vs-linkedlist-vs-hashmap

> Objects

* HashCode: This is the abstraction to get the identifier of the object.

> Semantice constructor

Many languages have an abstract constructor that doesn't allow verification of what is the message, and for that is recommended to implement a semantic constructor. 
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

> Memory

Heap memory: This memory divide into two spaces. the nursery (or young space), contains new objects and the objects lived long, garbage runs a process called young collection and moves to the old space and when the old space becomes full garbage runs a process called an old collection. When an object is large and doesn't fit inside a TLA, they are allocated directly to the heap.

**Got it from:** 
- https://docs.oracle.com/cd/E13150_01/jrockit_jvm/jrockit/geninfo/diagnos/garbage_collect.html#wp1085825
- https://www.baeldung.com/java-stack-heap

> Operators
- Arithmetic: +, -, *, /, %, ++, --
- Logical: &&, ||, !
- Bitwise: <<, >>, &, |, ^, ~
- Comparison: == , != , > , < , >= , <=
- Assignment: =, +=, -=, *=, /=, %=, &=, |=, ^=, >>=, <<=

**Got it from:** 
- https://www.w3schools.com/java/java_operators.asp
- https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html

### Versión 8

**I got it from:** https://www.digitalocean.com/community/tutorials/java-8-features-with-examples