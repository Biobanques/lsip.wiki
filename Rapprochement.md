Rapprochement
===============

This is the model class for table &quot;Rapprochement&quot;.

The followings are the available columns in table 'Rapprochement':


* Class name: Rapprochement
* Namespace: 
* Parent class: CActiveRecord





Properties
----------


### $validated

```
public integer $validated
```





* Visibility: **public**


### $ratio

```
public mixed $ratio
```





* Visibility: **public**


### $idRapprochement

```
public integer $idRapprochement
```





* Visibility: **public**


### $idPat1

```
public integer $idPat1
```





* Visibility: **public**


### $idPat2

```
public integer $idPat2
```





* Visibility: **public**


Methods
-------


### \Rapprochement::tableName()

```
string Rapprochement::\Rapprochement::tableName()()
```





* Visibility: **public**



### \Rapprochement::rules()

```
array Rapprochement::\Rapprochement::rules()()
```





* Visibility: **public**



### \Rapprochement::relations()

```
array Rapprochement::\Rapprochement::relations()()
```





* Visibility: **public**



### \Rapprochement::attributeLabels()

```
array Rapprochement::\Rapprochement::attributeLabels()()
```





* Visibility: **public**



### \Rapprochement::search()

```
\CActiveDataProvider Rapprochement::\Rapprochement::search()()
```

Retrieves a list of models based on the current search/filter conditions.

Typical useif($attributeName ==:
- Initialize the model fields with values from filter form.
- Execute this method to get CActiveDataProvider instance which will filter
models according to data in model fields.
- Pass data provider to CGridView, CListView or any similar widget.

* Visibility: **public**



### \Rapprochement::model()

```
\Rapprochement Rapprochement::\Rapprochement::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;



### \Rapprochement::getRapprochements()

```
mixed Rapprochement::\Rapprochement::getRapprochements()()
```





* Visibility: **public**



### \Rapprochement::getFusions()

```
mixed Rapprochement::\Rapprochement::getFusions()()
```





* Visibility: **public**



### \Rapprochement::getAllRelativePatients()

```
mixed Rapprochement::\Rapprochement::getAllRelativePatients()($baseId)
```





* Visibility: **public**

#### Arguments

* $baseId **mixed**



### \Rapprochement::getAllRelativeValidatedPatients()

```
mixed Rapprochement::\Rapprochement::getAllRelativeValidatedPatients()($baseId)
```





* Visibility: **public**

#### Arguments

* $baseId **mixed**



### \Rapprochement::setRatio()

```
mixed Rapprochement::\Rapprochement::setRatio()()
```





* Visibility: **public**



### \Rapprochement::getRatio()

```
mixed Rapprochement::\Rapprochement::getRatio()()
```





* Visibility: **public**


