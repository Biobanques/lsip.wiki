Patient
===============

This is the model class for table &quot;Patient&quot;.

The followings are the available columns in table 'Patient':


* Class name: Patient
* Namespace: 
* Parent class: CActiveRecord





Properties
----------


### $sourceId

```
public mixed $sourceId
```





* Visibility: **public**


### $birthName

```
public string $birthName
```





* Visibility: **public**


### $useName

```
public string $useName
```





* Visibility: **public**


### $firstName

```
public string $firstName
```





* Visibility: **public**


### $birthDate

```
public \date $birthDate
```





* Visibility: **public**


### $source

```
public integer $source
```





* Visibility: **public**


### $sex

```
public string $sex
```





* Visibility: **public**


### $id

```
public integer $id
```





* Visibility: **public**


Methods
-------


### \Patient::tableName()

```
string Patient::\Patient::tableName()()
```





* Visibility: **public**



### \Patient::rules()

```
array Patient::\Patient::rules()()
```





* Visibility: **public**



### \Patient::relations()

```
array Patient::\Patient::relations()()
```





* Visibility: **public**



### \Patient::attributeLabels()

```
array Patient::\Patient::attributeLabels()()
```





* Visibility: **public**



### \Patient::search()

```
\CActiveDataProvider Patient::\Patient::search()()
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
\Patient Patient::\Patient::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;



### \Patient::save()

```
mixed Patient::\Patient::save()($runValidation, $attributes)
```





* Visibility: **public**

#### Arguments

* $runValidation **mixed**
* $attributes **mixed**



### \Patient::afterValidate()

```
mixed Patient::\Patient::afterValidate()()
```





* Visibility: **public**


