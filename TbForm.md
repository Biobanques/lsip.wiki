TbForm
===============

Bootstrap form builder.




* Class name: TbForm
* Namespace: 
* Parent class: CForm





Properties
----------


### $buttonElementClass

```
public string $buttonElementClass = 'TbFormButtonElement'
```





* Visibility: **public**


### $inputElementClass

```
public string $inputElementClass = 'TbFormInputElement'
```





* Visibility: **public**


### $activeForm

```
public array $activeForm = array('class' => 'bootstrap.widgets.TbActiveForm')
```





* Visibility: **public**


Methods
-------


### \TbForm::renderElement()

```
string TbForm::\TbForm::renderElement()(mixed $element)
```

Renders a single element which could be an input element, a sub-form, a string, or a button.



* Visibility: **public**

#### Arguments

* $element **mixed** - &lt;p&gt;the form element to be rendered&lt;/p&gt;



### \TbForm::renderButtons()

```
string TbForm::\TbForm::renderButtons()()
```

Renders the {@link buttons} in this form.



* Visibility: **public**


