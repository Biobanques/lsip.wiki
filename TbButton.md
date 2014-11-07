TbButton
===============

Bootstrap button widget.




* Class name: TbButton
* Namespace: 
* Parent class: CWidget



Constants
----------


### BUTTON_LINK

```
const BUTTON_LINK = 'link'
```





### BUTTON_BUTTON

```
const BUTTON_BUTTON = 'button'
```





### BUTTON_SUBMIT

```
const BUTTON_SUBMIT = 'submit'
```





### BUTTON_SUBMITLINK

```
const BUTTON_SUBMITLINK = 'submitLink'
```





### BUTTON_RESET

```
const BUTTON_RESET = 'reset'
```





### BUTTON_AJAXLINK

```
const BUTTON_AJAXLINK = 'ajaxLink'
```





### BUTTON_AJAXBUTTON

```
const BUTTON_AJAXBUTTON = 'ajaxButton'
```





### BUTTON_AJAXSUBMIT

```
const BUTTON_AJAXSUBMIT = 'ajaxSubmit'
```





### BUTTON_INPUTBUTTON

```
const BUTTON_INPUTBUTTON = 'inputButton'
```





### BUTTON_INPUTSUBMIT

```
const BUTTON_INPUTSUBMIT = 'inputSubmit'
```





### TYPE_PRIMARY

```
const TYPE_PRIMARY = 'primary'
```





### TYPE_INFO

```
const TYPE_INFO = 'info'
```





### TYPE_SUCCESS

```
const TYPE_SUCCESS = 'success'
```





### TYPE_WARNING

```
const TYPE_WARNING = 'warning'
```





### TYPE_DANGER

```
const TYPE_DANGER = 'danger'
```





### TYPE_INVERSE

```
const TYPE_INVERSE = 'inverse'
```





### TYPE_LINK

```
const TYPE_LINK = 'link'
```





### SIZE_MINI

```
const SIZE_MINI = 'mini'
```





### SIZE_SMALL

```
const SIZE_SMALL = 'small'
```





### SIZE_LARGE

```
const SIZE_LARGE = 'large'
```





Properties
----------


### $buttonType

```
public string $buttonType = self::BUTTON_LINK
```





* Visibility: **public**


### $type

```
public string $type
```





* Visibility: **public**


### $size

```
public string $size
```





* Visibility: **public**


### $icon

```
public string $icon
```





* Visibility: **public**


### $label

```
public string $label
```





* Visibility: **public**


### $url

```
public string $url
```





* Visibility: **public**


### $block

```
public boolean $block = false
```





* Visibility: **public**


### $active

```
public boolean $active = false
```





* Visibility: **public**


### $disabled

```
public boolean $disabled = false
```





* Visibility: **public**


### $encodeLabel

```
public boolean $encodeLabel = true
```





* Visibility: **public**


### $toggle

```
public boolean $toggle
```





* Visibility: **public**


### $loadingText

```
public string $loadingText
```





* Visibility: **public**


### $completeText

```
public string $completeText
```





* Visibility: **public**


### $items

```
public array $items
```





* Visibility: **public**


### $htmlOptions

```
public array $htmlOptions = array()
```





* Visibility: **public**


### $ajaxOptions

```
public array $ajaxOptions = array()
```





* Visibility: **public**


### $dropdownOptions

```
public array $dropdownOptions = array()
```





* Visibility: **public**


Methods
-------


### \TbButton::init()

```
mixed TbButton::\TbButton::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbButton::run()

```
mixed TbButton::\TbButton::run()()
```

Runs the widget.



* Visibility: **public**



### \TbButton::createButton()

```
string TbButton::\TbButton::createButton()()
```

Creates the button element.



* Visibility: **protected**



### \TbButton::hasDropdown()

```
boolean TbButton::\TbButton::hasDropdown()()
```

Returns whether the button has a dropdown.



* Visibility: **protected**


