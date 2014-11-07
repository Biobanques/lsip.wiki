TbActiveForm
===============

Bootstrap active form widget.




* Class name: TbActiveForm
* Namespace: 
* Parent class: CActiveForm



Constants
----------


### TYPE_VERTICAL

```
const TYPE_VERTICAL = 'vertical'
```





### TYPE_INLINE

```
const TYPE_INLINE = 'inline'
```





### TYPE_HORIZONTAL

```
const TYPE_HORIZONTAL = 'horizontal'
```





### TYPE_SEARCH

```
const TYPE_SEARCH = 'search'
```





### INPUT_HORIZONTAL

```
const INPUT_HORIZONTAL = 'bootstrap.widgets.input.TbInputHorizontal'
```





### INPUT_INLINE

```
const INPUT_INLINE = 'bootstrap.widgets.input.TbInputInline'
```





### INPUT_SEARCH

```
const INPUT_SEARCH = 'bootstrap.widgets.input.TbInputSearch'
```





### INPUT_VERTICAL

```
const INPUT_VERTICAL = 'bootstrap.widgets.input.TbInputVertical'
```





Properties
----------


### $type

```
public string $type = self::TYPE_VERTICAL
```





* Visibility: **public**


### $input

```
public string $input
```





* Visibility: **public**


### $inlineErrors

```
public boolean $inlineErrors
```





* Visibility: **public**


Methods
-------


### \TbActiveForm::init()

```
mixed TbActiveForm::\TbActiveForm::init()()
```

Initializes the widget.

This renders the form open tag.

* Visibility: **public**



### \TbActiveForm::checkBoxRow()

```
string TbActiveForm::\TbActiveForm::checkBoxRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a checkbox input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::checkBoxListRow()

```
string TbActiveForm::\TbActiveForm::checkBoxListRow()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a checkbox list input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the list data&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::checkBoxListInlineRow()

```
string TbActiveForm::\TbActiveForm::checkBoxListInlineRow()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a checkbox list inline input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the list data&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::dropDownListRow()

```
string TbActiveForm::\TbActiveForm::dropDownListRow()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a drop-down list input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the list data&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::fileFieldRow()

```
string TbActiveForm::\TbActiveForm::fileFieldRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a file field input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::passwordFieldRow()

```
string TbActiveForm::\TbActiveForm::passwordFieldRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a password field input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::radioButtonRow()

```
string TbActiveForm::\TbActiveForm::radioButtonRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a radio button input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::radioButtonListRow()

```
string TbActiveForm::\TbActiveForm::radioButtonListRow()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a radio button list input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the list data&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::radioButtonListInlineRow()

```
string TbActiveForm::\TbActiveForm::radioButtonListInlineRow()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a radio button list inline input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the list data&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::textFieldRow()

```
string TbActiveForm::\TbActiveForm::textFieldRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a text field input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::textAreaRow()

```
string TbActiveForm::\TbActiveForm::textAreaRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a text area input row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::captchaRow()

```
string TbActiveForm::\TbActiveForm::captchaRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders a captcha row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::uneditableRow()

```
string TbActiveForm::\TbActiveForm::uneditableRow()(\CModel $model, string $attribute, array $htmlOptions)
```

Renders an uneditable text field row.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::checkBoxList()

```
string TbActiveForm::\TbActiveForm::checkBoxList()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a checkbox list for a model attribute.

This method is a wrapper of \CHtml::activeCheckBoxList.
Please check \CHtml::activeCheckBoxList for detailed information
about the parameters for this method.

* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;value-label pairs used to generate the check box list.&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML options.&lt;/p&gt;



### \TbActiveForm::radioButtonList()

```
string TbActiveForm::\TbActiveForm::radioButtonList()(\CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders a radio button list for a model attribute.

This method is a wrapper of \CHtml::activeRadioButtonList.
Please check \CHtml::activeRadioButtonList for detailed information
about the parameters for this method.

* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;value-label pairs used to generate the radio button list.&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML options.&lt;/p&gt;



### \TbActiveForm::inputsList()

```
string TbActiveForm::\TbActiveForm::inputsList()(boolean $checkbox, \CModel $model, string $attribute, array $data, array $htmlOptions)
```

Renders an input list.



* Visibility: **protected**

#### Arguments

* $checkbox **boolean** - &lt;p&gt;flag that indicates if the list is a checkbox-list.&lt;/p&gt;
* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;value-label pairs used to generate the input list.&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML options.&lt;/p&gt;



### \TbActiveForm::errorSummary()

```
string TbActiveForm::\TbActiveForm::errorSummary()(mixed $models, string $header, string $footer, array $htmlOptions)
```

Displays a summary of validation errors for one or several models.

This method is very similar to \CHtml::errorSummary except that it also works
when AJAX validation is performed.

* Visibility: **public**

#### Arguments

* $models **mixed** - &lt;p&gt;the models whose input errors are to be displayed. This can be either
a single model or an array of models.&lt;/p&gt;
* $header **string** - &lt;p&gt;a piece of HTML code that appears in front of the errors&lt;/p&gt;
* $footer **string** - &lt;p&gt;a piece of HTML code that appears at the end of the errors&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes to be rendered in the container div tag.&lt;/p&gt;



### \TbActiveForm::error()

```
string TbActiveForm::\TbActiveForm::error()(\CModel $model, string $attribute, array $htmlOptions, boolean $enableAjaxValidation, boolean $enableClientValidation)
```

Displays the first validation error for a model attribute.



* Visibility: **public**

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute name&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes to be rendered in the container div tag.&lt;/p&gt;
* $enableAjaxValidation **boolean** - &lt;p&gt;whether to enable AJAX validation for the specified attribute.&lt;/p&gt;
* $enableClientValidation **boolean** - &lt;p&gt;whether to enable client-side validation for the specified attribute.&lt;/p&gt;



### \TbActiveForm::renderError()

```
string TbActiveForm::\TbActiveForm::renderError()(\CModel $model, string $attribute, array $htmlOptions)
```

Displays the first validation error for a model attribute.



* Visibility: **protected**
* This method is **static**.

#### Arguments

* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute name&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes to be rendered in the container div tag.&lt;/p&gt;



### \TbActiveForm::inputRow()

```
string TbActiveForm::\TbActiveForm::inputRow()(string $type, \CModel $model, string $attribute, array $data, array $htmlOptions)
```

Creates an input row of a specific type.



* Visibility: **public**

#### Arguments

* $type **string** - &lt;p&gt;the input type&lt;/p&gt;
* $model **CModel** - &lt;p&gt;the data model&lt;/p&gt;
* $attribute **string** - &lt;p&gt;the attribute&lt;/p&gt;
* $data **array** - &lt;p&gt;the data for list inputs&lt;/p&gt;
* $htmlOptions **array** - &lt;p&gt;additional HTML attributes&lt;/p&gt;



### \TbActiveForm::getInputClassName()

```
string TbActiveForm::\TbActiveForm::getInputClassName()()
```

Returns the input widget class name suitable for the form.



* Visibility: **protected**


