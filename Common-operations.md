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

* `listCollection`, lists all collections contained in the database, these are the collections owned by the
profile of the applicant, including the ones he is a contributor of.
* `addCollection` method:
&nbsp;&nbsp;Create a new collection into Actorbase, accepting a String representing the name of the new collection; e.g.:

&nbsp;&nbsp;![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-AddCollection.png)

&nbsp;&nbsp;Add collection method could raise:

&nbsp;&nbsp;* **CollectionAlreadyExistsExc**: In case the name of the collection is already taken by another collection in Actorbase;
&nbsp;&nbsp;* **UndefinedCollectionExc**: In case the user tried to insert a new collection with an empty name.

* `insert` methods:
These methods come in two variants: the first one accepting a varargG of key-value tuple and the second one accepting an ActorbaseObject instance; e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Insert.png)

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Insert2.png)

Insert methods could raise:

* **DuplicateKeyExc**: In case of a key is already taken inside the collection.

* `remove` methods:
There are two variants of this method too, the usage is analogous to insert, e.g.:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Remove.png)

