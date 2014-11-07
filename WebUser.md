WebUser
===============

classe WebUser pour ajouter le statut admin et/ou admin biobank a un user.

Permet de gerer simplement les roles du user


* Class name: WebUser
* Namespace: 
* Parent class: CWebUser





Properties
----------


### $_user

```
private mixed $_user
```





* Visibility: **private**


### $admin

```
private mixed $admin = false
```





* Visibility: **private**


Methods
-------


### \WebUser::setAdmin()

```
mixed WebUser::\WebUser::setAdmin()(boolean $val)
```

set the admin value



* Visibility: **public**

#### Arguments

* $val **boolean**



### \WebUser::isAdmin()

```
boolean WebUser::\WebUser::isAdmin()()
```

return true if user is admin



* Visibility: **public**



### \WebUser::isBiobankAdmin()

```
boolean WebUser::\WebUser::isBiobankAdmin()()
```

return true if user is admin



* Visibility: **public**



### \WebUser::getUser()

```
mixed WebUser::\WebUser::getUser()()
```





* Visibility: **public**


