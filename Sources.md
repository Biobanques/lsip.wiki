Sources
===============

This is the model class for table &quot;Sources&quot;.

The followings are the available columns in table 'Sources':


* Class name: Sources
* Namespace: 
* Parent class: CActiveRecord





Properties
----------


### $id

```
public integer $id
```





* Visibility: **public**


### $name

```
public string $name
```





* Visibility: **public**


### $passphrase

```
public string $passphrase
```

The followings are the available model relations:



* Visibility: **public**


### $patients

```
public array<mixed,\Patient> $patients
```





* Visibility: **public**


Methods
-------


### \Sources::tableName()

```
string Sources::\Sources::tableName()()
```





* Visibility: **public**



### \Sources::rules()

```
array Sources::\Sources::rules()()
```





* Visibility: **public**



### \Sources::relations()

```
array Sources::\Sources::relations()()
```





* Visibility: **public**



### \Sources::attributeLabels()

```
array Sources::\Sources::attributeLabels()()
```





* Visibility: **public**



### \Sources::search()

```
\CActiveDataProvider Sources::\Sources::search()()
```

Retrieves a list of models based on the current search/filter conditions.

Typical usecase:
- Initialize the model fields with values from filter form.
- Execute this method to get CActiveDataProvider instance which will filter
models according to data in model fields.
- Pass data provider to CGridView, CListView or any similar widget.

* Visibility: **public**



### \Sources::model()

```
\Sources Sources::\Sources::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;


