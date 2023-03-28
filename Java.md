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

> Narrowing and Widening
- Narrowing: This is when you assign a larger primitive data to a smaller one.
- Widening: This is when you assign a smaller primitive data to a larger one.


### Review exam topics

#### Working with Java data types
_Use primitives and wrapper classes, including, operators, parentheses, type promotion and casting_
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

_Handle text using String and StringBuilder classes_

_Use local variable type inference, including as lambda parameters_


#### Controlling Program Flow
_Create and use loops, if/else, and switch statements_

#### Java Object-Oriented Approach
_Declare and instantiate Java objects including nested class objects, and explain objects' lifecycles (including creation, dereferencing by reassignment, and garbage collection)_

_Define and use fields and methods, including instance, static and overloaded methods_

_Initialize objects and their members using instance and static initialiser statements and constructors_

_Understand variable scopes, apply encapsulation and make objects immutable_

_Create and use subclasses and superclasses, including abstract classes_

_Utilize polymorphism and casting to call methods, differentiate object type versus reference type_

_Create and use interfaces, identify functional interfaces, and utilize private, static, and default methods_

_Create and use enumerations_

#### Exception Handling
_Handle exceptions using try/catch/finally clauses, try-with-resource, and multi-catch statements_

_Create and use custom exceptions_

#### Working with Arrays and Collections

_Use generics, including wildcards_

_Use a Java array and List, Set, Map and Deque collections, including convenience methods_

_Sort collections and arrays using Comparator and Comparable interfaces_

#### Working with Streams and Lambda expressions

_Implement functional interfaces using lambda expressions, including interfaces from the java.util.function package_

_Use Java Streams to filter, transform and process data_

_Perform decomposition and reduction, including grouping and partitioning on sequential and parallel streams_

#### Java Platform Module System

_Deploy and execute modular applications, including automatic modules_

_Declare, use, and expose modules, including the use of services_

#### Concurrency

_Create worker threads using Runnable and Callable, and manage concurrency using an ExecutorService and java.util.concurrent API_

_Develop thread-safe code, using different locking mechanisms and java.util.concurrent API_

#### Java I/O API

_Read and write console and file data using I/O Streams_

_Implement serialization and deserialization techniques on Java objects_

_Handle file system objects using java.nio.file API_

#### Secure Coding in Java SE Application

_Develop code that mitigates security threats such as denial of service, code injection, input validation and ensure data integrity_

_Secure resource access including filesystems, manage policies and execute privileged code_

#### Database Applications with JDBC

_Connect to and perform database SQL operations, process query results using JDBC API_

#### Localization

_Implement Localization using Locale, resource bundles, and Java APIs to parse and format messages, dates, and numbers_

#### Annotations

_Create, apply, and process annotations_

### Versión 8

[digitalocean](https://www.digitalocean.com/community/tutorials/java-8-features-with-examples)