WSPatient
===============

Extend Patient to give soap properties

The followings are the available columns in table 'Patient':


* Class name: WSPatient
* Namespace: 
* Parent class: [Patient](Patient.md)





Properties
----------


### $id

```
public integer $id
```





* Visibility: **public**


### $birthName

```
public mixed $birthName
```





* Visibility: **public**


### $useName

```
public mixed $useName
```





* Visibility: **public**


### $firstName

```
public mixed $firstName
```





* Visibility: **public**


### $birthDate

```
public mixed $birthDate
```





* Visibility: **public**


### $sex

```
public mixed $sex
```





* Visibility: **public**


### $source

```
public mixed $source
```





* Visibility: **public**


### $sourceId

```
public mixed $sourceId
```





* Visibility: **public**


Methods
-------


### \WSPatient::model()

```
\Patient WSPatient::\WSPatient::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;



### \Patient::tableName()

```
string WSPatient::\Patient::tableName()()
```





* Visibility: **public**



### \Patient::rules()

```
array WSPatient::\Patient::rules()()
```





* Visibility: **public**



### \Patient::relations()

```
array WSPatient::\Patient::relations()()
```





* Visibility: **public**



### \Patient::attributeLabels()

```
array WSPatient::\Patient::attributeLabels()()
```





* Visibility: **public**



### \Patient::search()

```
\CActiveDataProvider WSPatient::\Patient::search()()
```

Retrieves a list of models based on the current search/filter conditions.

Typical usecase:
- Initialize the model fields with values from filter form.
- Execute this method to get CActiveDataProvider instance which will filter
models according to data in model fields.
- Pass data provider to CGridView, CListView or any similar widget.

* Visibility: **public**



### \Patient::model()

```
\Patient WSPatient::\Patient::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;



### \Patient::save()

```
mixed WSPatient::\Patient::save()($runValidation, $attributes)
```





* Visibility: **public**

#### Arguments

* $runValidation **mixed**
* $attributes **mixed**



### \Patient::afterValidate()

```
mixed WSPatient::\Patient::afterValidate()()
```





* Visibility: **public**


