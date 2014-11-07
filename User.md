User
===============

This is the model class for table &quot;users&quot;.

The followings are the available columns in table 'users':


* Class name: User
* Namespace: 
* Parent class: CActiveRecord





Properties
----------


### $idusers

```
public integer $idusers
```





* Visibility: **public**


### $nom

```
public string $nom
```





* Visibility: **public**


### $prenom

```
public string $prenom
```





* Visibility: **public**


### $profil

```
public string $profil
```





* Visibility: **public**


### $login

```
public string $login
```





* Visibility: **public**


### $password

```
public string $password
```





* Visibility: **public**


Methods
-------


### \User::tableName()

```
string User::\User::tableName()()
```





* Visibility: **public**



### \User::rules()

```
array User::\User::rules()()
```





* Visibility: **public**



### \User::relations()

```
array User::\User::relations()()
```





* Visibility: **public**



### \User::attributeLabels()

```
array User::\User::attributeLabels()()
```





* Visibility: **public**



### \User::search()

```
\CActiveDataProvider User::\User::search()()
```

Retrieves a list of models based on the current search/filter conditions.

Typical usecase:
- Initialize the model fields with values from filter form.
- Execute this method to get CActiveDataProvider instance which will filter
models according to data in model fields.
- Pass data provider to CGridView, CListView or any similar widget.

* Visibility: **public**



### \User::model()

```
\User User::\User::model()(string $className)
```

Returns the static model of the specified AR class.

Please note that you should have this exact method in all your CActiveRecord descendants!

* Visibility: **public**
* This method is **static**.

#### Arguments

* $className **string** - &lt;p&gt;active record class name.&lt;/p&gt;


