TbPager
===============

Bootstrap pager.




* Class name: TbPager
* Namespace: 
* Parent class: CLinkPager



Constants
----------


### ALIGNMENT_CENTER

```
const ALIGNMENT_CENTER = 'centered'
```





### ALIGNMENT_RIGHT

```
const ALIGNMENT_RIGHT = 'right'
```





Properties
----------


### $alignment

```
public string $alignment
```





* Visibility: **public**


### $header

```
public string $header = ''
```





* Visibility: **public**


### $cssFile

```
public string $cssFile = false
```





* Visibility: **public**


### $displayFirstAndLast

```
public boolean $displayFirstAndLast = false
```





* Visibility: **public**


Methods
-------


### \TbPager::init()

```
mixed TbPager::\TbPager::init()()
```

Initializes the pager by setting some default property values.



* Visibility: **public**



### \TbPager::createPageButtons()

```
array TbPager::\TbPager::createPageButtons()()
```

Creates the page buttons.



* Visibility: **protected**



### \TbPager::createPageButton()

```
string TbPager::\TbPager::createPageButton()(string $label, integer $page, string $class, boolean $hidden, boolean $selected)
```

Creates a page button.

You may override this method to customize the page buttons.

* Visibility: **protected**

#### Arguments

* $label **string** - &lt;p&gt;the text label for the button&lt;/p&gt;
* $page **integer** - &lt;p&gt;the page number&lt;/p&gt;
* $class **string** - &lt;p&gt;the CSS class for the page button. This could be &#039;page&#039;, &#039;first&#039;, &#039;last&#039;, &#039;next&#039; or &#039;previous&#039;.&lt;/p&gt;
* $hidden **boolean** - &lt;p&gt;whether this page button is visible&lt;/p&gt;
* $selected **boolean** - &lt;p&gt;whether this page button is selected&lt;/p&gt;


