TbInputHorizontal
===============

Bootstrap horizontal form input widget.

Used for rendering inputs according to Bootstrap standards.


* Class name: TbInputHorizontal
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


### \TbInputHorizontal::run()

```
mixed TbInputHorizontal::\TbInputHorizontal::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInputHorizontal::getLabel()

```
string TbInputHorizontal::\TbInputHorizontal::getLabel()()
```

Returns the label for this block.



* Visibility: **protected**



### \TbInputHorizontal::checkBox()

```
string TbInputHorizontal::\TbInputHorizontal::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**



### \TbInputHorizontal::checkBoxList()

```
string TbInputHorizontal::\TbInputHorizontal::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**



### \TbInputHorizontal::checkBoxListInline()

```
string TbInputHorizontal::\TbInputHorizontal::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**



### \TbInputHorizontal::dropDownList()

```
string TbInputHorizontal::\TbInputHorizontal::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**



### \TbInputHorizontal::fileField()

```
string TbInputHorizontal::\TbInputHorizontal::fileField()()
```

Renders a file field.



* Visibility: **protected**



### \TbInputHorizontal::passwordField()

```
string TbInputHorizontal::\TbInputHorizontal::passwordField()()
```

Renders a password field.



* Visibility: **protected**



### \TbInputHorizontal::radioButton()

```
string TbInputHorizontal::\TbInputHorizontal::radioButton()()
```

Renders a radio button.



* Visibility: **protected**



### \TbInputHorizontal::radioButtonList()

```
string TbInputHorizontal::\TbInputHorizontal::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**



### \TbInputHorizontal::radioButtonListInline()

```
string TbInputHorizontal::\TbInputHorizontal::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**



### \TbInputHorizontal::textArea()

```
string TbInputHorizontal::\TbInputHorizontal::textArea()()
```

Renders a textarea.



* Visibility: **protected**



### \TbInputHorizontal::textField()

```
string TbInputHorizontal::\TbInputHorizontal::textField()()
```

Renders a text field.



* Visibility: **protected**



### \TbInputHorizontal::captcha()

```
string TbInputHorizontal::\TbInputHorizontal::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**



### \TbInputHorizontal::uneditableField()

```
string TbInputHorizontal::\TbInputHorizontal::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**



### \TbInput::init()

```
mixed TbInputHorizontal::\TbInput::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbInput::processHtmlOptions()

```
mixed TbInputHorizontal::\TbInput::processHtmlOptions()()
```

Processes the html options.



* Visibility: **protected**



### \TbInput::run()

```
mixed TbInputHorizontal::\TbInput::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInput::getLabel()

```
string TbInputHorizontal::\TbInput::getLabel()()
```

Returns the label for the input.



* Visibility: **protected**



### \TbInput::getPrepend()

```
string TbInputHorizontal::\TbInput::getPrepend()()
```

Returns the prepend element for the input.



* Visibility: **protected**



### \TbInput::getAppend()

```
string TbInputHorizontal::\TbInput::getAppend()()
```

Returns the append element for the input.



* Visibility: **protected**



### \TbInput::getAttributeId()

```
string TbInputHorizontal::\TbInput::getAttributeId()(string $attribute)
```

Returns the id that should be used for the specified attribute



* Visibility: **protected**

#### Arguments

* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;



### \TbInput::getError()

```
string TbInputHorizontal::\TbInput::getError()()
```

Returns the error text for the input.



* Visibility: **protected**



### \TbInput::getHint()

```
string TbInputHorizontal::\TbInput::getHint()()
```

Returns the hint text for the input.



* Visibility: **protected**



### \TbInput::getContainerCssClass()

```
string TbInputHorizontal::\TbInput::getContainerCssClass()()
```

Returns the container CSS class for the input.



* Visibility: **protected**



### \TbInput::getAddonCssClass()

```
string TbInputHorizontal::\TbInput::getAddonCssClass()()
```

Returns the input container CSS classes.



* Visibility: **protected**



### \TbInput::hasAddOn()

```
boolean TbInputHorizontal::\TbInput::hasAddOn()()
```

Returns whether the input has an add-on (prepend and/or append).



* Visibility: **protected**



### \TbInput::checkBox()

```
string TbInputHorizontal::\TbInput::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxList()

```
string TbInputHorizontal::\TbInput::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxListInline()

```
string TbInputHorizontal::\TbInput::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::dropDownList()

```
string TbInputHorizontal::\TbInput::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::fileField()

```
string TbInputHorizontal::\TbInput::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::passwordField()

```
string TbInputHorizontal::\TbInput::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButton()

```
string TbInputHorizontal::\TbInput::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonList()

```
string TbInputHorizontal::\TbInput::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonListInline()

```
string TbInputHorizontal::\TbInput::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textArea()

```
string TbInputHorizontal::\TbInput::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textField()

```
string TbInputHorizontal::\TbInput::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::captcha()

```
string TbInputHorizontal::\TbInput::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::uneditableField()

```
string TbInputHorizontal::\TbInput::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is **abstract**.


