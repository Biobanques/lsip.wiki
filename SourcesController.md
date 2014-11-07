SourcesController
===============

Controller is the customized base controller class.

All controller classes for this application should extend from this base class.


* Class name: SourcesController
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


### \SourcesController::filters()

```
array SourcesController::\SourcesController::filters()()
```





* Visibility: **public**



### \SourcesController::accessRules()

```
array SourcesController::\SourcesController::accessRules()()
```

Specifies the access control rules.

This method is used by the 'accessControl' filter.

* Visibility: **public**



### \SourcesController::actionView()

```
mixed SourcesController::\SourcesController::actionView()(integer $id)
```

Displays a particular model.



* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be displayed&lt;/p&gt;



### \SourcesController::actionCreate()

```
mixed SourcesController::\SourcesController::actionCreate()()
```

Creates a new model.

If creation is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**



### \SourcesController::actionUpdate()

```
mixed SourcesController::\SourcesController::actionUpdate()(integer $id)
```

Updates a particular model.

If update is successful, the browser will be redirected to the 'view' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be updated&lt;/p&gt;



### \SourcesController::actionDelete()

```
mixed SourcesController::\SourcesController::actionDelete()(integer $id)
```

Deletes a particular model.

If deletion is successful, the browser will be redirected to the 'admin' page.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be deleted&lt;/p&gt;



### \SourcesController::actionIndex()

```
mixed SourcesController::\SourcesController::actionIndex()()
```

Lists all models.



* Visibility: **public**



### \SourcesController::actionAdmin()

```
mixed SourcesController::\SourcesController::actionAdmin()()
```

Manages all models.



* Visibility: **public**



### \SourcesController::loadModel()

```
\Sources SourcesController::\SourcesController::loadModel()(integer $id)
```

Returns the data model based on the primary key given in the GET variable.

If the data model is not found, an HTTP exception will be raised.

* Visibility: **public**

#### Arguments

* $id **integer** - &lt;p&gt;the ID of the model to be loaded&lt;/p&gt;



### \SourcesController::performAjaxValidation()

```
mixed SourcesController::\SourcesController::performAjaxValidation()(\Sources $model)
```

Performs the AJAX validation.



* Visibility: **protected**

#### Arguments

* $model **[Sources](Sources.md)** - &lt;p&gt;the model to be validated&lt;/p&gt;



### \Controller::init()

```
mixed SourcesController::\Controller::init()()
```





* Visibility: **public**


