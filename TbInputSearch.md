TbInputSearch
===============

Bootstrap vertical form input widget.

Used for rendering inputs according to Bootstrap standards.


* Class name: TbInputSearch
* Namespace: 
* Parent class: [TbInputInline](TbInputInline.md)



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


### \TbInputSearch::searchField()

```
string TbInputSearch::\TbInputSearch::searchField()()
```

Renders a text field.



* Visibility: **protected**



### \TbInput::dropDownList()

```
string TbInputSearch::\TbInput::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::passwordField()

```
string TbInputSearch::\TbInput::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textArea()

```
string TbInputSearch::\TbInput::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::textField()

```
string TbInputSearch::\TbInput::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBox()

```
string TbInputSearch::\TbInput::checkBox()()
```

Renders a checkbox.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxList()

```
string TbInputSearch::\TbInput::checkBoxList()()
```

Renders a list of checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::checkBoxListInline()

```
string TbInputSearch::\TbInput::checkBoxListInline()()
```

Renders a list of inline checkboxes.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::fileField()

```
string TbInputSearch::\TbInput::fileField()()
```

Renders a file field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButton()

```
string TbInputSearch::\TbInput::radioButton()()
```

Renders a radio button.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonList()

```
string TbInputSearch::\TbInput::radioButtonList()()
```

Renders a list of radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::radioButtonListInline()

```
string TbInputSearch::\TbInput::radioButtonListInline()()
```

Renders a list of inline radio buttons.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::captcha()

```
string TbInputSearch::\TbInput::captcha()()
```

Renders a CAPTCHA.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::uneditableField()

```
string TbInputSearch::\TbInput::uneditableField()()
```

Renders an uneditable field.



* Visibility: **protected**
* This method is **abstract**.



### \TbInput::init()

```
mixed TbInputSearch::\TbInput::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbInput::processHtmlOptions()

```
mixed TbInputSearch::\TbInput::processHtmlOptions()()
```

Processes the html options.



* Visibility: **protected**



### \TbInput::run()

```
mixed TbInputSearch::\TbInput::run()()
```

Runs the widget.



* Visibility: **public**



### \TbInput::getLabel()

```
string TbInputSearch::\TbInput::getLabel()()
```

Returns the label for the input.



* Visibility: **protected**



### \TbInput::getPrepend()

```
string TbInputSearch::\TbInput::getPrepend()()
```

Returns the prepend element for the input.



* Visibility: **protected**



### \TbInput::getAppend()

```
string TbInputSearch::\TbInput::getAppend()()
```

Returns the append element for the input.



* Visibility: **protected**



### \TbInput::getAttributeId()

```
string TbInputSearch::\TbInput::getAttributeId()(string $attribute)
```

Returns the id that should be used for the specified attribute



* Visibility: **protected**

#### Arguments

* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;



### \TbInput::getError()

```
string TbInputSearch::\TbInput::getError()()
```

Returns the error text for the input.



* Visibility: **protected**



### \TbInput::getHint()

```
string TbInputSearch::\TbInput::getHint()()
```

Returns the hint text for the input.



* Visibility: **protected**



### \TbInput::getContainerCssClass()

```
string TbInputSearch::\TbInput::getContainerCssClass()()
```

Returns the container CSS class for the input.



* Visibility: **protected**



### \TbInput::getAddonCssClass()

```
string TbInputSearch::\TbInput::getAddonCssClass()()
```

Returns the input container CSS classes.



* Visibility: **protected**



### \TbInput::hasAddOn()

```
boolean TbInputSearch::\TbInput::hasAddOn()()
```

Returns whether the input has an add-on (prepend and/or append).



* Visibility: **protected**



### \TbInputInline::dropDownList()

```
string TbInputInline::\TbInputInline::dropDownList()()
```

Renders a drop down list (select).



* Visibility: **protected**
* This method is defined by [TbInputInline](TbInputInline.md)



### \TbInputInline::passwordField()

```
string TbInputInline::\TbInputInline::passwordField()()
```

Renders a password field.



* Visibility: **protected**
* This method is defined by [TbInputInline](TbInputInline.md)



### \TbInputInline::textArea()

```
string TbInputInline::\TbInputInline::textArea()()
```

Renders a textarea.



* Visibility: **protected**
* This method is defined by [TbInputInline](TbInputInline.md)



### \TbInputInline::textField()

```
string TbInputInline::\TbInputInline::textField()()
```

Renders a text field.



* Visibility: **protected**
* This method is defined by [TbInputInline](TbInputInline.md)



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


