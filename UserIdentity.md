UserIdentity
===============

UserIdentity represents the data needed to identity a user.

It contains the authentication method that checks if the provided
data can identity the user.


* Class name: UserIdentity
* Namespace: 
* Parent class: CUserIdentity



Constants
----------


### ERROR_INACTIVE

```
const ERROR_INACTIVE = 3
```





Properties
----------


### $id

```
private mixed $id
```





* Visibility: **private**


Methods
-------


### \UserIdentity::authenticate()

```
boolean UserIdentity::\UserIdentity::authenticate()()
```

Authenticates a user.

In practical applications, this should be changed to authenticate
against some persistent user identity storage (e.g. database).

* Visibility: **public**



### \UserIdentity::getId()

```
mixed UserIdentity::\UserIdentity::getId()()
```





* Visibility: **public**


