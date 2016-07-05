# Contributor management

Each user in Actorbase has the possibility to add and remove contributors to his collections, a user can be
added with two levels of permissions:

* _read_, means that a user can only make read operations on the collection without modifying it, it is represented by a Boolean set to false ;
* _read-write_, means that a user can make read and write operations on the collection, it is represented by a 
Boolean set to true.

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Contributor.png)

## Administrative operations

Actorbase expects two kind of users, common and administrator. The last one has some privileges over the others, such as a wider range of collections (all database) with read-write permissions, and capabilities of adding and removing users to and from the system, and finally resetting the password of given users.

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Driver-Administrative.png)

Administrative operations could raise some exceptions:
 
* **UndefinedUsernameExc**: In case of addition of a new user with an empty username;
* **UsernameNotFoundExc**: In case the username inserted in the remove command is not found.

## Failure management


In addition to all exceptions that could be raised, there is one error that is shared by every method and that is in case of a communication error, which can be caused by not receiving a response from the server in a predetermined time or if the destination address is unreachable, the driver will launch a timeout connection exception.