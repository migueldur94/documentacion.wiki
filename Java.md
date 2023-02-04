### Concepts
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

### Versión 8

**I got it from:** https://www.digitalocean.com/community/tutorials/java-8-features-with-examples