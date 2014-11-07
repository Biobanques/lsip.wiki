TbGridView
===============

Bootstrap Zii grid view.




* Class name: TbGridView
* Namespace: 
* Parent class: CGridView



Constants
----------


### TYPE_STRIPED

```
const TYPE_STRIPED = 'striped'
```





### TYPE_BORDERED

```
const TYPE_BORDERED = 'bordered'
```





### TYPE_CONDENSED

```
const TYPE_CONDENSED = 'condensed'
```





### TYPE_HOVER

```
const TYPE_HOVER = 'hover'
```





Properties
----------


### $type

```
public string $type
```





* Visibility: **public**


### $pagerCssClass

```
public string $pagerCssClass = 'pagination'
```





* Visibility: **public**


### $pager

```
public array $pager = array('class' => 'bootstrap.widgets.TbPager')
```





* Visibility: **public**


### $cssFile

```
public string $cssFile = false
```





* Visibility: **public**


Methods
-------


### \TbGridView::init()

```
mixed TbGridView::\TbGridView::init()()
```

Initializes the widget.



* Visibility: **public**



### \TbGridView::initColumns()

```
mixed TbGridView::\TbGridView::initColumns()()
```

Creates column objects and initializes them.



* Visibility: **protected**



### \TbGridView::createDataColumn()

```
\TbDataColumn|\CDataColumn TbGridView::\TbGridView::createDataColumn()(mixed $text)
```

Creates a column based on a shortcut column specification string.



* Visibility: **protected**

#### Arguments

* $text **mixed** - &lt;p&gt;the column specification string&lt;/p&gt;


