Bootstrap
===============

Bootstrap application component.




* Class name: Bootstrap
* Namespace: 
* Parent class: CApplicationComponent



Constants
----------


### PLUGIN_AFFIX

```
const PLUGIN_AFFIX = 'affix'
```





### PLUGIN_ALERT

```
const PLUGIN_ALERT = 'alert'
```





### PLUGIN_BUTTON

```
const PLUGIN_BUTTON = 'button'
```





### PLUGIN_CAROUSEL

```
const PLUGIN_CAROUSEL = 'carousel'
```





### PLUGIN_COLLAPSE

```
const PLUGIN_COLLAPSE = 'collapse'
```





### PLUGIN_DROPDOWN

```
const PLUGIN_DROPDOWN = 'dropdown'
```





### PLUGIN_MODAL

```
const PLUGIN_MODAL = 'modal'
```





### PLUGIN_POPOVER

```
const PLUGIN_POPOVER = 'popover'
```





### PLUGIN_SCROLLSPY

```
const PLUGIN_SCROLLSPY = 'scrollspy'
```





### PLUGIN_TAB

```
const PLUGIN_TAB = 'tab'
```





### PLUGIN_TOOLTIP

```
const PLUGIN_TOOLTIP = 'tooltip'
```





### PLUGIN_TRANSITION

```
const PLUGIN_TRANSITION = 'transition'
```





### PLUGIN_TYPEAHEAD

```
const PLUGIN_TYPEAHEAD = 'typeahead'
```





Properties
----------


### $plugins

```
public array $plugins = array()
```





* Visibility: **public**


### $forceCopyAssets

```
public boolean $forceCopyAssets = false
```





* Visibility: **public**


### $_assetsUrl

```
protected mixed $_assetsUrl
```





* Visibility: **protected**


Methods
-------


### \Bootstrap::registerCoreCss()

```
mixed Bootstrap::\Bootstrap::registerCoreCss()()
```

Registers the Bootstrap CSS.



* Visibility: **public**



### \Bootstrap::registerResponsiveCss()

```
mixed Bootstrap::\Bootstrap::registerResponsiveCss()()
```

Registers the Bootstrap responsive CSS.



* Visibility: **public**



### \Bootstrap::registerYiiCss()

```
mixed Bootstrap::\Bootstrap::registerYiiCss()()
```

Registers the Yii-specific CSS missing from Bootstrap.



* Visibility: **public**



### \Bootstrap::registerAllCss()

```
mixed Bootstrap::\Bootstrap::registerAllCss()()
```

Registers all Bootstrap CSS.



* Visibility: **public**



### \Bootstrap::registerCoreScripts()

```
mixed Bootstrap::\Bootstrap::registerCoreScripts()()
```

Registers the core JavaScript.



* Visibility: **public**



### \Bootstrap::registerJS()

```
mixed Bootstrap::\Bootstrap::registerJS()(integer $position)
```

Registers the Bootstrap JavaScript.



* Visibility: **protected**

#### Arguments

* $position **integer** - &lt;p&gt;the position of the JavaScript code.&lt;/p&gt;



### \Bootstrap::register()

```
mixed Bootstrap::\Bootstrap::register()()
```

Registers all Bootstrap CSS and JavaScript.



* Visibility: **public**



### \Bootstrap::registerAffix()

```
mixed Bootstrap::\Bootstrap::registerAffix()(string $selector, array $options)
```

Registers the Bootstrap affix plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerAlert()

```
mixed Bootstrap::\Bootstrap::registerAlert()(string $selector, array $options)
```

Registers the Bootstrap alert plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerButton()

```
mixed Bootstrap::\Bootstrap::registerButton()(string $selector, array $options)
```

Registers the Bootstrap buttons plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerCarousel()

```
mixed Bootstrap::\Bootstrap::registerCarousel()(string $selector, array $options)
```

Registers the Bootstrap carousel plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerCollapse()

```
mixed Bootstrap::\Bootstrap::registerCollapse()(string $selector, array $options)
```

Registers the Bootstrap collapse plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerDropdown()

```
mixed Bootstrap::\Bootstrap::registerDropdown()(string $selector, array $options)
```

Registers the Bootstrap dropdowns plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerModal()

```
mixed Bootstrap::\Bootstrap::registerModal()(string $selector, array $options)
```

Registers the Bootstrap modal plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerScrollSpy()

```
mixed Bootstrap::\Bootstrap::registerScrollSpy()(string $selector, array $options)
```

Registers the Bootstrap scrollspy plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerPopover()

```
mixed Bootstrap::\Bootstrap::registerPopover()(string $selector, array $options)
```

Registers the Bootstrap popover plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerTabs()

```
mixed Bootstrap::\Bootstrap::registerTabs()(string $selector, array $options)
```

Registers the Bootstrap tabs plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerTooltip()

```
mixed Bootstrap::\Bootstrap::registerTooltip()(string $selector, array $options)
```

Registers the Bootstrap tooltip plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerTypeahead()

```
mixed Bootstrap::\Bootstrap::registerTypeahead()(string $selector, array $options)
```

Registers the Bootstrap typeahead plugin.



* Visibility: **public**

#### Arguments

* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::registerPlugin()

```
mixed Bootstrap::\Bootstrap::registerPlugin()(string $name, string $selector, array $options)
```

Registers a Bootstrap JavaScript plugin.



* Visibility: **protected**

#### Arguments

* $name **string** - &lt;p&gt;the name of the plugin&lt;/p&gt;
* $selector **string** - &lt;p&gt;the CSS selector&lt;/p&gt;
* $options **array** - &lt;p&gt;the plugin options&lt;/p&gt;



### \Bootstrap::getAssetsUrl()

```
string Bootstrap::\Bootstrap::getAssetsUrl()()
```

Returns the URL to the published assets folder.



* Visibility: **protected**



### \Bootstrap::getVersion()

```
string Bootstrap::\Bootstrap::getVersion()()
```

Returns the extension version number.



* Visibility: **public**


