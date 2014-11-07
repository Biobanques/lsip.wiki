TbInputVertical
===============

Bootstrap vertical form input widget.

Used for rendering inputs according to Bootstrap standards.


* Class name: TbInputVertical
* Namespace: 
* Parent class: [TbInput](TbInput.md)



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


### \TbInputVertical::checkBox()

```
string TbInputVertical::\TbInputVertical::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**



### \TbInputVertical::checkBoxList()

```
string TbInputVertical::\TbInputVertical::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**



### \TbInputVertical::checkBoxListInline()

```
string TbInputVertical::\TbInputVertical::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**



### \TbInputVertical::dropDownList()

```
string TbInputVertical::\TbInputVertical::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**



### \TbInputVertical::fileField()

```
string TbInputVertical::\TbInputVertical::fileField()()
```

Renders a file field.



* Visibility: **protected**



### \TbInputVertical::passwordField()

```
string TbInputVertical::\TbInputVertical::passwordField()()
```

Renders a password field.



* Visibility: **protected**



### \TbInputVertical::radioButton()

```
string TbInputVertical::\TbInputVertical::radioButton()()
```

Renders a radio button.



* Visibility: **protected**



### \TbInputVertical::radioButtonList()

```
string TbInputVertical::\TbInputVertical::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**



### \TbInputVertical::radioButtonListInline()

```
string TbInputVertical::\TbInputVertical::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**



### \TbInputVertical::textArea()

```
string TbInputVertical::\TbInputVertical::textArea()()
```

Renders a textarea.



* Visibility: **protected**



### \TbInputVertical::textField()

```
string TbInputVertical::\TbInputVertical::textField()()
```

Renders a text field.



* Visibility: **protected**



### \TbInputVertical::captcha()

```
string TbInputVertical::\TbInputVertical::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**



### \TbInputVertical::uneditableField()

```
string TbInputVertical::\TbInputVertical::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**



### \TbInput::init()

```
mixed TbInputVertical::\TbInput::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbInput::processHtmlOptions()

```
mixed TbInputVertical::\TbInput::processHtmlOptions()()
```

Processes the html options.



* Visibility: **protected**



### \TbInput::run()

```
mixed TbInputVertical::\TbInput::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInput::getLabel()

```
string TbInputVertical::\TbInput::getLabel()()
```

Returns the label for the input.



* Visibility: **protected**



### \TbInput::getPrepend()

```
string TbInputVertical::\TbInput::getPrepend()()
```

Returns the prepend element for the input.



* Visibility: **protected**



### \TbInput::getAppend()

```
string TbInputVertical::\TbInput::getAppend()()
```

Returns the append element for the input.



* Visibility: **protected**



### \TbInput::getAttributeId()

```
string TbInputVertical::\TbInput::getAttributeId()(string $attribute)
```

Returns the id that should be used for the specified attribute



* Visibility: **protected**

#### Arguments

* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;



### \TbInput::getError()

```
string TbInputVertical::\TbInput::getError()()
```

Returns the error text for the input.



* Visibility: **protected**



### \TbInput::getHint()

```
string TbInputVertical::\TbInput::getHint()()
```

Returns the hint text for the input.



* Visibility: **protected**



### \TbInput::getContainerCssClass()

```
string TbInputVertical::\TbInput::getContainerCssClass()()
```

Returns the container CSS class for the input.



* Visibility: **protected**



### \TbInput::getAddonCssClass()

```
string TbInputVertical::\TbInput::getAddonCssClass()()
```

Returns the input container CSS classes.



* Visibility: **protected**



### \TbInput::hasAddOn()

```
boolean TbInputVertical::\TbInput::hasAddOn()()
```

Returns whether the input has an add-on (prepend and/or append).



* Visibility: **protected**



### \TbInput::checkBox()

```
string TbInputVertical::\TbInput::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxList()

```
string TbInputVertical::\TbInput::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxListInline()

```
string TbInputVertical::\TbInput::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::dropDownList()

```
string TbInputVertical::\TbInput::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::fileField()

```
string TbInputVertical::\TbInput::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::passwordField()

```
string TbInputVertical::\TbInput::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButton()

```
string TbInputVertical::\TbInput::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonList()

```
string TbInputVertical::\TbInput::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonListInline()

```
string TbInputVertical::\TbInput::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textArea()

```
string TbInputVertical::\TbInput::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textField()

```
string TbInputVertical::\TbInput::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::captcha()

```
string TbInputVertical::\TbInput::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::uneditableField()

```
string TbInputVertical::\TbInput::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is **abstract**.


