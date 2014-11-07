TbBaseMenu
===============






* Class name: TbBaseMenu
* Namespace: 
* This is an **abstract** class
* Parent class: CMenu







Methods
-------


### \TbBaseMenu::getDividerCssClass()

```
string TbBaseMenu::\TbBaseMenu::getDividerCssClass()()
```

Returns the divider css class.



* Visibility: **public**
* This method is **abstract**.



### \TbBaseMenu::getDropdownCssClass()

```
string TbBaseMenu::\TbBaseMenu::getDropdownCssClass()()
```

Returns the dropdown css class.



* Visibility: **public**
* This method is **abstract**.



### \TbBaseMenu::isVertical()

```
boolean TbBaseMenu::\TbBaseMenu::isVertical()()
```

Returns whether this is a vertical menu.



* Visibility: **public**
* This method is **abstract**.



### \TbBaseMenu::renderMenu()

```
mixed TbBaseMenu::\TbBaseMenu::renderMenu()(array $items)
```

Renders the menu items.



* Visibility: **protected**

#### Arguments

* $items **array** - &lt;p&gt;menu items. Each menu item will be an array with at least two elements: &#039;label&#039; and &#039;active&#039;.
It may have three other optional elements: &#039;items&#039;, &#039;linkOptions&#039; and &#039;itemOptions&#039;.&lt;/p&gt;



### \TbBaseMenu::renderMenuItem()

```
string TbBaseMenu::\TbBaseMenu::renderMenuItem()(array $item)
```

Renders the content of a menu item.

Note that the container and the sub-menus are not rendered here.

* Visibility: **protected**

#### Arguments

* $item **array** - &lt;p&gt;the menu item to be rendered. Please see {@link items} on what data might be in the item.&lt;/p&gt;



### \TbBaseMenu::normalizeItems()

```
array TbBaseMenu::\TbBaseMenu::normalizeItems()(array $items, string $route, boolean $active)
```

Normalizes the {@link items} property so that the 'active' state is properly identified for every menu item.



* Visibility: **protected**

#### Arguments

* $items **array** - &lt;p&gt;the items to be normalized.&lt;/p&gt;
* $route **string** - &lt;p&gt;the route of the current request.&lt;/p&gt;
* $active **boolean** - &lt;p&gt;whether there is an active child menu item.&lt;/p&gt;


