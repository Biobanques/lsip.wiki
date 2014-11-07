DocsCommand
===============






* Class name: DocsCommand
* Namespace: 
* Parent class: CConsoleCommand



Constants
----------


### URL_PATTERN

```
const URL_PATTERN = '/\{\{([^\}]+)\|([^\}]+)\}\}/'
```





Properties
----------


### $classes

```
public mixed $classes
```





* Visibility: **public**


### $views

```
public mixed $views
```





* Visibility: **public**


### $packages

```
public mixed $packages
```





* Visibility: **public**


### $pageTitle

```
public mixed $pageTitle
```





* Visibility: **public**


### $themePath

```
public mixed $themePath
```





* Visibility: **public**


### $currentClass

```
public mixed $currentClass
```





* Visibility: **public**


### $currentView

```
public mixed $currentView
```





* Visibility: **public**


### $baseSourceUrl

```
public mixed $baseSourceUrl = false
```





* Visibility: **public**


### $frameworkSourceUrl

```
public mixed $frameworkSourceUrl = "http://code.google.com/p/yii/source/browse"
```





* Visibility: **public**


### $version

```
public mixed $version
```





* Visibility: **public**


### $enableViews

```
public mixed $enableViews = true
```





* Visibility: **public**


### $appOptions

```
public mixed $appOptions = array()
```





* Visibility: **public**


### $yiiOptions

```
public mixed $yiiOptions = array()
```





* Visibility: **public**


Methods
-------


### \DocsCommand::getHelp()

```
mixed DocsCommand::\DocsCommand::getHelp()()
```





* Visibility: **public**



### \DocsCommand::run()

```
mixed DocsCommand::\DocsCommand::run()($args)
```

Execute the action.



* Visibility: **public**

#### Arguments

* $args **mixed**



### \DocsCommand::buildPackages()

```
mixed DocsCommand::\DocsCommand::buildPackages()($docPath)
```





* Visibility: **protected**

#### Arguments

* $docPath **mixed**



### \DocsCommand::buildKeywords()

```
mixed DocsCommand::\DocsCommand::buildKeywords()($docPath)
```





* Visibility: **protected**

#### Arguments

* $docPath **mixed**



### \DocsCommand::render()

```
mixed DocsCommand::\DocsCommand::render()($view, $data, $return, $layout)
```





* Visibility: **public**

#### Arguments

* $view **mixed**
* $data **mixed**
* $return **mixed**
* $layout **mixed**



### \DocsCommand::renderPartial()

```
mixed DocsCommand::\DocsCommand::renderPartial()($view, $data, $return)
```





* Visibility: **public**

#### Arguments

* $view **mixed**
* $data **mixed**
* $return **mixed**



### \DocsCommand::renderSourceLink()

```
mixed DocsCommand::\DocsCommand::renderSourceLink()($sourcePath, $line)
```





* Visibility: **public**

#### Arguments

* $sourcePath **mixed**
* $line **mixed**



### \DocsCommand::highlight()

```
mixed DocsCommand::\DocsCommand::highlight()($code, $limit)
```





* Visibility: **public**

#### Arguments

* $code **mixed**
* $limit **mixed**



### \DocsCommand::buildOfflinePages()

```
mixed DocsCommand::\DocsCommand::buildOfflinePages()($docPath, $themePath)
```





* Visibility: **protected**

#### Arguments

* $docPath **mixed**
* $themePath **mixed**



### \DocsCommand::buildOnlinePages()

```
mixed DocsCommand::\DocsCommand::buildOnlinePages()($docPath, $themePath)
```





* Visibility: **protected**

#### Arguments

* $docPath **mixed**
* $themePath **mixed**



### \DocsCommand::buildModel()

```
mixed DocsCommand::\DocsCommand::buildModel()($sourcePath)
```





* Visibility: **protected**

#### Arguments

* $sourcePath **mixed**



### \DocsCommand::renderInheritance()

```
mixed DocsCommand::\DocsCommand::renderInheritance()($class)
```





* Visibility: **public**

#### Arguments

* $class **mixed**



### \DocsCommand::renderImplements()

```
mixed DocsCommand::\DocsCommand::renderImplements()($class)
```





* Visibility: **public**

#### Arguments

* $class **mixed**



### \DocsCommand::renderSubclasses()

```
mixed DocsCommand::\DocsCommand::renderSubclasses()($class)
```





* Visibility: **public**

#### Arguments

* $class **mixed**



### \DocsCommand::renderViews()

```
mixed DocsCommand::\DocsCommand::renderViews()($class)
```





* Visibility: **public**

#### Arguments

* $class **mixed**



### \DocsCommand::renderTypeUrl()

```
mixed DocsCommand::\DocsCommand::renderTypeUrl()($type)
```





* Visibility: **public**

#### Arguments

* $type **mixed**



### \DocsCommand::renderSubjectUrl()

```
mixed DocsCommand::\DocsCommand::renderSubjectUrl()($type, $subject, $text)
```





* Visibility: **public**

#### Arguments

* $type **mixed**
* $subject **mixed**
* $text **mixed**



### \DocsCommand::renderPropertySignature()

```
mixed DocsCommand::\DocsCommand::renderPropertySignature()($property)
```





* Visibility: **public**

#### Arguments

* $property **mixed**



### \DocsCommand::fixMethodAnchor()

```
mixed DocsCommand::\DocsCommand::fixMethodAnchor()($class, $name)
```





* Visibility: **public**

#### Arguments

* $class **mixed**
* $name **mixed**



### \DocsCommand::fixOfflineLink()

```
mixed DocsCommand::\DocsCommand::fixOfflineLink()($matches)
```





* Visibility: **protected**

#### Arguments

* $matches **mixed**



### \DocsCommand::fixOnlineLink()

```
mixed DocsCommand::\DocsCommand::fixOnlineLink()($matches)
```





* Visibility: **protected**

#### Arguments

* $matches **mixed**


