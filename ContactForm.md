ContactForm
===============

ContactForm class.

ContactForm is the data structure for keeping
contact form data. It is used by the 'contact' action of 'SiteController'.


* Class name: ContactForm
* Namespace: 
* Parent class: CFormModel





Properties
----------


### $name

```
public mixed $name
```





* Visibility: **public**


### $email

```
public mixed $email
```





* Visibility: **public**


### $subject

```
public mixed $subject
```





* Visibility: **public**


### $body

```
public mixed $body
```





* Visibility: **public**


### $verifyCode

```
public mixed $verifyCode
```





* Visibility: **public**


Methods
-------


### \ContactForm::rules()

```
mixed ContactForm::\ContactForm::rules()()
```

Declares the validation rules.



* Visibility: **public**



### \ContactForm::attributeLabels()

```
mixed ContactForm::\ContactForm::attributeLabels()()
```

Declares customized attribute labels.

If not declared here, an attribute would have a label that is
the same as its name with the first letter in upper case.

* Visibility: **public**


