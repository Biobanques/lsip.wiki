TbInput
===============

Bootstrap input widget.

Used for rendering inputs according to Bootstrap standards.


* Class name: TbInput
* Namespace: 
* This is an **abstract** class
* Parent class: CInputWidget



Constants
----------


### TYPE_CHECKBOX

```
const TYPE_CHECKBOX = 'checkbox'
```





### TYPE_CHECKBOXLIST

```
const TYPE_CHECKBOXLIST = 'checkboxlist'
```





### TYPE_CHECKBOXLIST_INLINE

```
const TYPE_CHECKBOXLIST_INLINE = 'checkboxlist_inline'
```





### TYPE_DROPDOWN

```
const TYPE_DROPDOWN = 'dropdownlist'
```





### TYPE_FILE

```
const TYPE_FILE = 'filefield'
```





### TYPE_PASSWORD

```
const TYPE_PASSWORD = 'password'
```





### TYPE_RADIO

```
const TYPE_RADIO = 'radiobutton'
```





### TYPE_RADIOLIST

```
const TYPE_RADIOLIST = 'radiobuttonlist'
```





### TYPE_RADIOLIST_INLINE

```
const TYPE_RADIOLIST_INLINE = 'radiobuttonlist_inline'
```





### TYPE_TEXTAREA

```
const TYPE_TEXTAREA = 'textarea'
```





### TYPE_TEXT

```
const TYPE_TEXT = 'text'
```





### TYPE_CAPTCHA

```
const TYPE_CAPTCHA = 'captcha'
```





### TYPE_UNEDITABLE

```
const TYPE_UNEDITABLE = 'uneditable'
```





Properties
----------


### $form

```
public \TbActiveForm $form
```





* Visibility: **public**


### $label

```
public string $label
```





* Visibility: **public**


### $type

```
public string $type
```





* Visibility: **public**


### $data

```
public array $data = array()
```





* Visibility: **public**


### $prependText

```
public string $prependText
```





* Visibility: **public**


### $appendText

```
public string $appendText
```





* Visibility: **public**


### $hintText

```
public string $hintText
```





* Visibility: **public**


### $labelOptions

```
public array $labelOptions = array()
```





* Visibility: **public**


### $prependOptions

```
public array $prependOptions = array()
```





* Visibility: **public**


### $appendOptions

```
public array $appendOptions = array()
```





* Visibility: **public**


### $hintOptions

```
public array $hintOptions = array()
```





* Visibility: **public**


### $errorOptions

```
public array $errorOptions = array()
```





* Visibility: **public**


### $captchaOptions

```
public array $captchaOptions = array()
```





* Visibility: **public**


Methods
-------


### \TbInput::init()

```
mixed TbInput::\TbInput::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbInput::processHtmlOptions()

```
mixed TbInput::\TbInput::processHtmlOptions()()
```

Processes the html options.



* Visibility: **protected**



### \TbInput::run()

```
mixed TbInput::\TbInput::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInput::getLabel()

```
string TbInput::\TbInput::getLabel()()
```

Returns the label for the input.



* Visibility: **protected**



### \TbInput::getPrepend()

```
string TbInput::\TbInput::getPrepend()()
```

Returns the prepend element for the input.



* Visibility: **protected**



### \TbInput::getAppend()

```
string TbInput::\TbInput::getAppend()()
```

Returns the append element for the input.



* Visibility: **protected**



### \TbInput::getAttributeId()

```
string TbInput::\TbInput::getAttributeId()(string $attribute)
```

Returns the id that should be used for the specified attribute



* Visibility: **protected**

#### Arguments

* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;



### \TbInput::getError()

```
string TbInput::\TbInput::getError()()
```

Returns the error text for the input.



* Visibility: **protected**



### \TbInput::getHint()

```
string TbInput::\TbInput::getHint()()
```

Returns the hint text for the input.



* Visibility: **protected**



### \TbInput::getContainerCssClass()

```
string TbInput::\TbInput::getContainerCssClass()()
```

Returns the container CSS class for the input.



* Visibility: **protected**



### \TbInput::getAddonCssClass()

```
string TbInput::\TbInput::getAddonCssClass()()
```

Returns the input container CSS classes.



* Visibility: **protected**



### \TbInput::hasAddOn()

```
boolean TbInput::\TbInput::hasAddOn()()
```

Returns whether the input has an add-on (prepend and/or append).



* Visibility: **protected**



### \TbInput::checkBox()

```
string TbInput::\TbInput::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxList()

```
string TbInput::\TbInput::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxListInline()

```
string TbInput::\TbInput::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::dropDownList()

```
string TbInput::\TbInput::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::fileField()

```
string TbInput::\TbInput::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::passwordField()

```
string TbInput::\TbInput::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButton()

```
string TbInput::\TbInput::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonList()

```
string TbInput::\TbInput::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonListInline()

```
string TbInput::\TbInput::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textArea()

```
string TbInput::\TbInput::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textField()

```
string TbInput::\TbInput::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::captcha()

```
string TbInput::\TbInput::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::uneditableField()

```
string TbInput::\TbInput::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is **abstract**.


