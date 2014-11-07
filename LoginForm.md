LoginForm
===============

LoginForm class.

LoginForm is the data structure for keeping
user login form data. It is used by the 'login' action of 'SiteController'.


* Class name: LoginForm
* Namespace: 
* Parent class: CFormModel





Properties
----------


### $username

```
public mixed $username
```





* Visibility: **public**


### $password

```
public mixed $password
```





* Visibility: **public**


### $rememberMe

```
public mixed $rememberMe
```





* Visibility: **public**


### $_identity

```
private mixed $_identity
```





* Visibility: **private**


Methods
-------


### \LoginForm::rules()

```
mixed LoginForm::\LoginForm::rules()()
```

Declares the validation rules.

The rules state that username and password are required,
and password needs to be authenticated.

* Visibility: **public**



### \LoginForm::attributeLabels()

```
mixed LoginForm::\LoginForm::attributeLabels()()
```

Declares attribute labels.



* Visibility: **public**



### \LoginForm::authenticate()

```
mixed LoginForm::\LoginForm::authenticate()($attribute, $params)
```

Authenticates the password.

This is the 'authenticate' validator as declared in rules().

* Visibility: **public**

#### Arguments

* $attribute **mixed**
* $params **mixed**



### \LoginForm::login()

```
boolean LoginForm::\LoginForm::login()()
```

Logs in the user using the given username and password in the model.



* Visibility: **public**


