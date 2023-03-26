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

> Iterations
- Buble Sort (O(n^2)): Need to iterate n^2 time to order the collection e.i: If there are 10 items, the program in a bad case is going to iterate 10*10 so 100 times.
- Quick Sort (O(n(log n))): Divide the array in 2 and divide again every part in two and end start to order the items and join every piece i.e: If there are 10, in the bad case is going to iterate 40 times.

### Review exam topics

#### Working with Java data types

> Operators
- Arithmetic: +, -, *, /, %, ++, --
- Logical: &&, ||, !
- Bitwise: <<, >>, &, |, ^, ~
- Comparison: == , != , > , < , >= , <=
- Assignment: =, +=, -=, *=, /=, %=, &=, |=, ^=, >>=, <<=

[w3schools](https://www.w3schools.com/java/java_operators.asp)
[docs.oracle](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)


> Data type values
- byte (Byte): 8-bit
- short (Short): 16-bit
- int (Int): 32-bit
- long (Long): 64-bit
- float (Float): 32-bit
- double (Double): 64-bit
- boolean (Boolean): true or false
- char (Character): 16-bit

[docs.oracle](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)

### Versión 8

[digitalocean](https://www.digitalocean.com/community/tutorials/java-8-features-with-examples)