RapprochementController
===============

Controller is the customized base controller class.

All controller classes for this application should extend from this base class.


* Class name: RapprochementController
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


### \RapprochementController::filters()

```
array RapprochementController::\RapprochementController::filters()()
```





* Visibility: **public**



### \RapprochementController::accessRules()

```
array RapprochementController::\RapprochementController::accessRules()()
```

Specifies the access control rules.

This method is used by the 'accessControl' filter.

* Visibility: **public**



### \RapprochementController::actionView()

```
mixed RapprochementController::\RapprochementController::actionView()(integer $id)
```

Displays a particular model.



* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be displayed&lt;/p&gt;



### \RapprochementController::actionValidate()

```
mixed RapprochementController::\RapprochementController::actionValidate()()
```





* Visibility: **public**



### \RapprochementController::actionCreate()

```
mixed RapprochementController::\RapprochementController::actionCreate()()
```

Creates a new model.

If creation is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**



### \RapprochementController::actionUpdate()

```
mixed RapprochementController::\RapprochementController::actionUpdate()(integer $id)
```

Updates a particular model.

If update is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be updated&lt;/p&gt;



### \RapprochementController::actionDelete()

```
mixed RapprochementController::\RapprochementController::actionDelete()(integer $id)
```

Deletes a particular model.

If deletion is successful, the browser will be redirected to the 'admin' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be deleted&lt;/p&gt;



### \RapprochementController::actionIndex()

```
mixed RapprochementController::\RapprochementController::actionIndex()()
```

Lists all models.



* Visibility: **public**



### \RapprochementController::actionManageRapprochements()

```
mixed RapprochementController::\RapprochementController::actionManageRapprochements()()
```

Lists all Rapprochements where source->pat1 != source->pat2.



* Visibility: **public**



### \RapprochementController::validate()

```
mixed RapprochementController::\RapprochementController::validate()($id, $value)
```





* Visibility: **public**

#### Arguments

* $id **mixed**
* $value **mixed**



### \RapprochementController::actionManageFusions()

```
mixed RapprochementController::\RapprochementController::actionManageFusions()()
```

Lists all Rapprochements where source->pat1 == source->pat2.



* Visibility: **public**



### \RapprochementController::actionAdmin()

```
mixed RapprochementController::\RapprochementController::actionAdmin()()
```

Manages all models.



* Visibility: **public**



### \RapprochementController::loadModel()

```
\Rapprochement RapprochementController::\RapprochementController::loadModel()(integer $id)
```

Returns the data model based on the primary key given in the GET variable.

If the data model is not found, an HTTP exception will be raised.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be loaded&lt;/p&gt;



### \RapprochementController::performAjaxValidation()

```
mixed RapprochementController::\RapprochementController::performAjaxValidation()(\Rapprochement $model)
```

Performs the AJAX validation.



* Visibility: **protected**

#### Arguments

* $model **[Rapprochement](Rapprochement.md)** - &lt;p&gt;the model to be validated&lt;/p&gt;



### \Controller::init()

```
mixed RapprochementController::\Controller::init()()
```





* Visibility: **public**


