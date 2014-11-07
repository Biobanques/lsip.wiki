TbTabs
===============

Bootstrap JavaScript tabs widget.




* Class name: TbTabs
* Namespace: 
* Parent class: CWidget



Constants
----------


### PLACEMENT_ABOVE

```
const PLACEMENT_ABOVE = 'above'
```





### PLACEMENT_BELOW

```
const PLACEMENT_BELOW = 'below'
```





### PLACEMENT_LEFT

```
const PLACEMENT_LEFT = 'left'
```





### PLACEMENT_RIGHT

```
const PLACEMENT_RIGHT = 'right'
```





Properties
----------


### $type

```
public string $type = \TbMenu::TYPE_TABS
```





* Visibility: **public**


### $placement

```
public string $placement
```





* Visibility: **public**


### $tabs

```
public array $tabs = array()
```





* Visibility: **public**


### $encodeLabel

```
public boolean $encodeLabel = true
```





* Visibility: **public**


### $events

```
public array<mixed,string> $events = array()
```





* Visibility: **public**


### $htmlOptions

```
public array $htmlOptions = array()
```





* Visibility: **public**


Methods
-------


### \TbTabs::init()

```
mixed TbTabs::\TbTabs::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbTabs::run()

```
mixed TbTabs::\TbTabs::run()()
```

Run this widget.



* Visibility: **public**



### \TbTabs::normalizeTabs()

```
array TbTabs::\TbTabs::normalizeTabs()(array $tabs, array $panes, integer $i)
```

Normalizes the tab configuration.



* Visibility: **protected**

#### Arguments

* $tabs **array** - &lt;p&gt;the tab configuration&lt;/p&gt;
* $panes **array** - &lt;p&gt;a reference to the panes array&lt;/p&gt;
* $i **integer** - &lt;p&gt;the current index&lt;/p&gt;


