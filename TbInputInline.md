TbInputInline
===============

Bootstrap vertical form input widget.

Used for rendering inputs according to Bootstrap standards.


* Class name: TbInputInline
* Namespace: 
* Parent class: [TbInputVertical](TbInputVertical.md)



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


### \TbInputInline::dropDownList()

```
string TbInputInline::\TbInputInline::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**



### \TbInputInline::passwordField()

```
string TbInputInline::\TbInputInline::passwordField()()
```

Renders a password field.



* Visibility: **protected**



### \TbInputInline::textArea()

```
string TbInputInline::\TbInputInline::textArea()()
```

Renders a textarea.



* Visibility: **protected**



### \TbInputInline::textField()

```
string TbInputInline::\TbInputInline::textField()()
```

Renders a text field.



* Visibility: **protected**



### \TbInput::checkBox()

```
string TbInputInline::\TbInput::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxList()

```
string TbInputInline::\TbInput::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxListInline()

```
string TbInputInline::\TbInput::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::dropDownList()

```
string TbInputInline::\TbInput::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::fileField()

```
string TbInputInline::\TbInput::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::passwordField()

```
string TbInputInline::\TbInput::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButton()

```
string TbInputInline::\TbInput::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonList()

```
string TbInputInline::\TbInput::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonListInline()

```
string TbInputInline::\TbInput::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textArea()

```
string TbInputInline::\TbInput::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textField()

```
string TbInputInline::\TbInput::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::captcha()

```
string TbInputInline::\TbInput::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::uneditableField()

```
string TbInputInline::\TbInput::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::init()

```
mixed TbInputInline::\TbInput::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbInput::processHtmlOptions()

```
mixed TbInputInline::\TbInput::processHtmlOptions()()
```

Processes the html options.



* Visibility: **protected**



### \TbInput::run()

```
mixed TbInputInline::\TbInput::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInput::getLabel()

```
string TbInputInline::\TbInput::getLabel()()
```

Returns the label for the input.



* Visibility: **protected**



### \TbInput::getPrepend()

```
string TbInputInline::\TbInput::getPrepend()()
```

Returns the prepend element for the input.



* Visibility: **protected**



### \TbInput::getAppend()

```
string TbInputInline::\TbInput::getAppend()()
```

Returns the append element for the input.



* Visibility: **protected**



### \TbInput::getAttributeId()

```
string TbInputInline::\TbInput::getAttributeId()(string $attribute)
```

Returns the id that should be used for the specified attribute



* Visibility: **protected**

#### Arguments

* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;



### \TbInput::getError()

```
string TbInputInline::\TbInput::getError()()
```

Returns the error text for the input.



* Visibility: **protected**



### \TbInput::getHint()

```
string TbInputInline::\TbInput::getHint()()
```

Returns the hint text for the input.



* Visibility: **protected**



### \TbInput::getContainerCssClass()

```
string TbInputInline::\TbInput::getContainerCssClass()()
```

Returns the container CSS class for the input.



* Visibility: **protected**



### \TbInput::getAddonCssClass()

```
string TbInputInline::\TbInput::getAddonCssClass()()
```

Returns the input container CSS classes.



* Visibility: **protected**



### \TbInput::hasAddOn()

```
boolean TbInputInline::\TbInput::hasAddOn()()
```

Returns whether the input has an add-on (prepend and/or append).



* Visibility: **protected**



### \TbInputVertical::checkBox()

```
string TbInputVertical::\TbInputVertical::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::checkBoxList()

```
string TbInputVertical::\TbInputVertical::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::checkBoxListInline()

```
string TbInputVertical::\TbInputVertical::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::dropDownList()

```
string TbInputVertical::\TbInputVertical::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::fileField()

```
string TbInputVertical::\TbInputVertical::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::passwordField()

```
string TbInputVertical::\TbInputVertical::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::radioButton()

```
string TbInputVertical::\TbInputVertical::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::radioButtonList()

```
string TbInputVertical::\TbInputVertical::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::radioButtonListInline()

```
string TbInputVertical::\TbInputVertical::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::textArea()

```
string TbInputVertical::\TbInputVertical::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::textField()

```
string TbInputVertical::\TbInputVertical::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::captcha()

```
string TbInputVertical::\TbInputVertical::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)



### \TbInputVertical::uneditableField()

```
string TbInputVertical::\TbInputVertical::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is defined by [TbInputVertical](TbInputVertical.md)


