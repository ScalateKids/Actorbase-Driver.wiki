# Actorbase driver

## Quick Start

The most common operations include:

* Authentication;
* Profile management operations;
* Collections operations;
* Administrative operations.

```scala
  import com.actorbase.driver._
  import scala.pickling._, Defaults._
  import scala.pickling.binary._

  val client = ActorbaseDriver()
  val coll = client.addCollection("people")
  // just a "key" -> "value" pair
  coll.insert("key" -> "value")
  // creating a simple Person class
  case class Person(name: String, age: Int)
  // class Person must be serialized
  // e.g. with scala pickling
  val steven = Person("Steven", 64).pickle.value    // here we have an array of bytes
  val sylvester = Person("Steven", 70).pickle.value // serialized ready to be stored
  // insert Person type object..
  coll.insert("Seagal" -> steven)
  //..and another two
  coll.insert("Schwarzenegger" -> Person("Arnold", 68), "Stallone" -> sylvester)
  // finally two totally different item
  coll.insert("Foo" -> 42, "bar" -> "baz")
  // printing all collection contents
  for ((k, v) <- coll)
    println(s"$k -> $v")
  // find some keys inside collection and do operations
  for ((k, v) <- coll.find("Arnold", "Foo")) {
    // operations...
  }
  // using find and as to read contents
  val content = coll.find("Foo").as[Int]("Foo") // content = 42
  // get all collections owned on the database
  val myCollections = client.getCollections
  // drop collection 'people'
  myCollections.drop("people")
```
These are some of the most common operations that the driver allows the user to do, there is not too much
boilerplate code, and it is possible to make operations directly on objects representing Actorbase collections in a purely OOP (Object Oriented Programming) fashion.
As explained in the snippet image these objects also retain some of the common functional constructs (e.g. foreach), so it’s possible to apply custom functions to every item of the collection.
