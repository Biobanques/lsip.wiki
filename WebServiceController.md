WebServiceController
===============

Controller is the customized base controller class.

All controller classes for this application should extend from this base class.


* Class name: WebServiceController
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


### \WebServiceController::actions()

```
mixed WebServiceController::\WebServiceController::actions()()
```

Declares class-based actions.



* Visibility: **public**



### \WebServiceController::login()

```
string WebServiceController::\WebServiceController::login()(string $name, string $password)
```





* Visibility: **public**

#### Arguments

* $name **string**
* $password **string**



### \WebServiceController::authenticateBySession()

```
mixed WebServiceController::\WebServiceController::authenticateBySession()($sessionKey)
```

authenticates a user via the sessionid
throws an exception on error



* Visibility: **protected**

#### Arguments

* $sessionKey **mixed**



### \WebServiceController::getRapprochedId()

```
array WebServiceController::\WebServiceController::getRapprochedId()(string $sessionKey, integer $baseId)
```





* Visibility: **public**

#### Arguments

* $sessionKey **string**
* $baseId **integer**



### \WebServiceController::addPatientWs()

```
integer WebServiceController::\WebServiceController::addPatientWs()($sessionKey, \WSPatient $patientBase)
```





* Visibility: **public**

#### Arguments

* $sessionKey **mixed**
* $patientBase **[WSPatient](WSPatient.md)**



### \WebServiceController::updatePatient()

```
boolean WebServiceController::\WebServiceController::updatePatient()($sessionKey, \WSPatient $patientBase)
```





* Visibility: **public**

#### Arguments

* $sessionKey **mixed**
* $patientBase **[WSPatient](WSPatient.md)**



### \WebServiceController::getIdFromLocalId()

```
integer WebServiceController::\WebServiceController::getIdFromLocalId()($sessionKey, $source, $sourceId)
```





* Visibility: **public**

#### Arguments

* $sessionKey **mixed**
* $source **mixed**
* $sourceId **mixed**



### \WebServiceController::getIdWs()

```
string WebServiceController::\WebServiceController::getIdWs()($sessionKey, $patient)
```





* Visibility: **public**

#### Arguments

* $sessionKey **mixed**
* $patient **mixed**



### \WebServiceController::addPatient()

```
mixed WebServiceController::\WebServiceController::addPatient()($base)
```





* Visibility: **public**

#### Arguments

* $base **mixed**



### \Controller::init()

```
mixed WebServiceController::\Controller::init()()
```





* Visibility: **public**


