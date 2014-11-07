TbButtonColumn
===============

Bootstrap button column widget.

Used to set buttons to use Glyphicons instead of the defaults images.


* Class name: TbButtonColumn
* Namespace: 
* Parent class: CButtonColumn





Properties
----------


### $viewButtonIcon

```
public string $viewButtonIcon = 'eye-open'
```





* Visibility: **public**


### $updateButtonIcon

```
public string $updateButtonIcon = 'pencil'
```





* Visibility: **public**


### $deleteButtonIcon

```
public string $deleteButtonIcon = 'trash'
```





* Visibility: **public**


Methods
-------


### \TbButtonColumn::initDefaultButtons()

```
mixed TbButtonColumn::\TbButtonColumn::initDefaultButtons()()
```

Initializes the default buttons (view, update and delete).



* Visibility: **protected**



### \TbButtonColumn::renderButton()

```
mixed TbButtonColumn::\TbButtonColumn::renderButton()(string $id, array $button, integer $row, mixed $data)
```

Renders a link button.



* Visibility: **protected**

#### Arguments

* $id **string** - &lt;p&gt;the ID of the button&lt;/p&gt;
* $button **array** - &lt;p&gt;the button configuration which may contain &#039;label&#039;, &#039;url&#039;, &#039;imageUrl&#039; and &#039;options&#039; elements.&lt;/p&gt;
* $row **integer** - &lt;p&gt;the row number (zero-based)&lt;/p&gt;
* $data **mixed** - &lt;p&gt;the data object associated with the row&lt;/p&gt;


