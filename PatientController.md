PatientController
===============

Controller is the customized base controller class.

All controller classes for this application should extend from this base class.


* Class name: PatientController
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


### \PatientController::filters()

```
array PatientController::\PatientController::filters()()
```





* Visibility: **public**



### \PatientController::actions()

```
mixed PatientController::\PatientController::actions()()
```





* Visibility: **public**



### \PatientController::accessRules()

```
array PatientController::\PatientController::accessRules()()
```

Specifies the access control rules.

This method is used by the 'accessControl' filter.

* Visibility: **public**



### \PatientController::actionView()

```
mixed PatientController::\PatientController::actionView()($id)
```





* Visibility: **public**

#### Arguments

* $id **mixed**



### \PatientController::actionCreate()

```
mixed PatientController::\PatientController::actionCreate()()
```

Creates a new model.

If creation is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**



### \PatientController::actionUpdate()

```
mixed PatientController::\PatientController::actionUpdate()(integer $id)
```

Updates a particular model.

If update is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be updated&lt;/p&gt;



### \PatientController::actionDelete()

```
mixed PatientController::\PatientController::actionDelete()(integer $id)
```

Deletes a particular model.

If deletion is successful, the browser will be redirected to the 'admin' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be deleted&lt;/p&gt;



### \PatientController::actionIndex()

```
mixed PatientController::\PatientController::actionIndex()()
```

Lists all models.



* Visibility: **public**



### \PatientController::actionAdmin()

```
mixed PatientController::\PatientController::actionAdmin()()
```

Manages all models.



* Visibility: **public**



### \PatientController::loadModel()

```
\Patient PatientController::\PatientController::loadModel()(integer $id)
```

Returns the data model based on the primary key given in the GET variable.

If the data model is not found, an HTTP exception will be raised.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be loaded&lt;/p&gt;



### \PatientController::performAjaxValidation()

```
mixed PatientController::\PatientController::performAjaxValidation()(\Patient $model)
```

Performs the AJAX validation.



* Visibility: **protected**

#### Arguments

* $model **[Patient](Patient.md)** - &lt;p&gt;the model to be validated&lt;/p&gt;



### \PatientController::findRapprochement()

```
mixed PatientController::\PatientController::findRapprochement()($model)
```





* Visibility: **public**

#### Arguments

* $model **mixed**



### \Controller::init()

```
mixed PatientController::\Controller::init()()
```





* Visibility: **public**


