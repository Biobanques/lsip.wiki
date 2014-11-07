SiteController
===============

Controller is the customized base controller class.

All controller classes for this application should extend from this base class.


* Class name: SiteController
* Namespace: 
* Parent class: [Controller](Controller.md)





Properties
----------


### $layout

```
public string $layout = '//layouts/column1'
```





* Visibility: **public**


### $menu

```
public array $menu = array()
```





* Visibility: **public**


### $breadcrumbs

```
public array $breadcrumbs = array()
```





* Visibility: **public**


Methods
-------


### \SiteController::actions()

```
mixed SiteController::\SiteController::actions()()
```

Declares class-based actions.



* Visibility: **public**



### \SiteController::accessRules()

```
mixed SiteController::\SiteController::accessRules()()
```





* Visibility: **public**



### \SiteController::actionIndex()

```
mixed SiteController::\SiteController::actionIndex()()
```

This is the default 'index' action that is invoked
when an action is not explicitly requested by users.



* Visibility: **public**



### \SiteController::actionError()

```
mixed SiteController::\SiteController::actionError()()
```

This is the action to handle external exceptions.



* Visibility: **public**



### \SiteController::actionContact()

```
mixed SiteController::\SiteController::actionContact()()
```

Displays the contact page



* Visibility: **public**



### \SiteController::actionLogin()

```
mixed SiteController::\SiteController::actionLogin()()
```

Displays the login page



* Visibility: **public**



### \SiteController::actionLogout()

```
mixed SiteController::\SiteController::actionLogout()()
```

Logs out the current user and redirect to homepage.



* Visibility: **public**



### \SiteController::actionDetectRapprochement()

```
mixed SiteController::\SiteController::actionDetectRapprochement()()
```





* Visibility: **public**



### \SiteController::actionChangeId()

```
mixed SiteController::\SiteController::actionChangeId()()
```





* Visibility: **public**



### \SiteController::actionChangeBD()

```
mixed SiteController::\SiteController::actionChangeBD()()
```





* Visibility: **public**



### \Controller::init()

```
mixed SiteController::\Controller::init()()
```





* Visibility: **public**


