# Common operations

## Authentication 

Although in the future there may be the possibility to make some operations as an anonymous user, at the current state the only possible action that a non-logged-in user can do with ActorbaseDriver is the authentication. This method sends a login request to the server-side of the system and, according to the response, it will return an ActorbaseService or an ActorbaseAdminServices. These two objects give the methods to actually make all operations on the database, the main difference is that ActorbaseAdminServices allows to do some high-level administrative operations on the users and the collections of the system.
Authentication method could raise **WrongCredentialExc** exception, in case wrong credentials has been sent to the server.

## Profile management

_ActorbaseDriver_ provides a method to modify the current password, associated to an user profile. e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-UserManagement.png)

This method could raise:

* **WrongPasswordExc** In case the user made a mistake inserting the current password;
* **WrongNewPasswordExc** In case the new password does not meet the Actorbase password rules.

### Credential rules

Usernames can not be an empty string or have any blank spaces, every password must contain at least one uppercase and one lowercase letter, one digit and must be at least 8 characters long.

## Collections operations

As previously explained, operations on the collections can be done in a purely OOP fashion, this means that all methods that return an ActorbaseCollection, give the possibility to call all collection-management methods:

### listCollection
`listCollection`, lists all collections contained in the database, these are the collections owned by the
profile of the applicant, including the ones he is a contributor of.
### addCollection
`addCollection` method creates a new collection into Actorbase, accepting a String representing the name of the new collection; e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-AddCollection.png)

Add collection method could raise:

* **CollectionAlreadyExistsExc**: In case the name of the collection is already taken by another collection in Actorbase;
* **UndefinedCollectionExc**: In case the user tried to insert a new collection with an empty name.

### Insert methods
These methods come in two variants: the first one accepting a varargG of key-value tuple and the second one accepting an ActorbaseObject instance; e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Insert.png)

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Insert2.png)

Insert methods could raise:

* **DuplicateKeyExc**: In case of a key is already taken inside the collection.

### Remove methods
There are two variants of this method too, the usage is analogous to insert, e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Remove.png)

### Find method
This method accepts one or more Strings representing keys to be retrieved from the collection; once again the usage is similar to the insert and remove methods, e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Find.png)

### Drop methods
Again this method has multiple variants, there is the _dropCollections_ that can be used to wipe out all the database, e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-DropCollections.png)

the `drop` inside an `ActorbaseCollection` object:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Drop.png)

and finally `drop` inside an `ActorbaseCollectionMap`, it takes a vararg of String representing a sequence
of collections to be removed e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Drop2.png)

### Printing collections
All objects returned `ActorbaseDriver` have an override to the method `toString` that returns a pretty formatted JSON (JavaScript Object Notation) String, e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Printing.png)

it’s also possible to print all collections owned:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Printing2.png)

### Count 

`count` items inside a collection e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Counting.png)

### Import 

`importFromFile` method that allows to import a (possibly) large number of collections directly into Actorbase

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Import.png)

This method could raise:

* **UndefinedFileExc**: in case the file has not been found at the given path in the filesystem;
* **MalformedFileExc**: in case the file is not in JSON format or it is not a valid JSON.

### Export 

`exportToFile` method that allows to export one or more collections to a specified path on the filesystem

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Export.png)

