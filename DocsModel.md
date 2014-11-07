DocsModel
===============

DocsModel represents the documentation for the application AND the Yii framework.




* Class name: DocsModel
* Namespace: 





Properties
----------


### $classes

```
public mixed $classes = array()
```





* Visibility: **public**


### $views

```
public mixed $views = array()
```





* Visibility: **public**


### $packages

```
public mixed $packages
```





* Visibility: **public**


### $_currentClass

```
private mixed $_currentClass
```





* Visibility: **private**


Methods
-------


### \DocsModel::build()

```
mixed DocsModel::\DocsModel::build()($sourceFiles, $viewFiles)
```





* Visibility: **public**

#### Arguments

* $sourceFiles **mixed**
* $viewFiles **mixed**



### \DocsModel::findClasses()

```
mixed DocsModel::\DocsModel::findClasses()($sourceFiles)
```





* Visibility: **protected**

#### Arguments

* $sourceFiles **mixed**



### \DocsModel::findViews()

```
mixed DocsModel::\DocsModel::findViews()($sourceFiles)
```





* Visibility: **protected**

#### Arguments

* $sourceFiles **mixed**



### \DocsModel::processViews()

```
mixed DocsModel::\DocsModel::processViews()()
```





* Visibility: **protected**



### \DocsModel::processView()

```
mixed DocsModel::\DocsModel::processView()($filename, $source)
```





* Visibility: **protected**

#### Arguments

* $filename **mixed**
* $source **mixed**



### \DocsModel::processClasses()

```
mixed DocsModel::\DocsModel::processClasses()()
```





* Visibility: **protected**



### \DocsModel::processClass()

```
mixed DocsModel::\DocsModel::processClass()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::processComment()

```
mixed DocsModel::\DocsModel::processComment()($doc, $comment)
```





* Visibility: **protected**

#### Arguments

* $doc **mixed**
* $comment **mixed**



### \DocsModel::processDescription()

```
mixed DocsModel::\DocsModel::processDescription()($text)
```





* Visibility: **protected**

#### Arguments

* $text **mixed**



### \DocsModel::processCode()

```
mixed DocsModel::\DocsModel::processCode()($matches)
```





* Visibility: **protected**

#### Arguments

* $matches **mixed**



### \DocsModel::resolveInternalUrl()

```
mixed DocsModel::\DocsModel::resolveInternalUrl()($url)
```





* Visibility: **protected**

#### Arguments

* $url **mixed**



### \DocsModel::getMethodUrl()

```
mixed DocsModel::\DocsModel::getMethodUrl()($class, $method)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**
* $method **mixed**



### \DocsModel::processLink()

```
mixed DocsModel::\DocsModel::processLink()($matches)
```





* Visibility: **protected**

#### Arguments

* $matches **mixed**



### \DocsModel::processInclude()

```
mixed DocsModel::\DocsModel::processInclude()($matches)
```





* Visibility: **protected**

#### Arguments

* $matches **mixed**



### \DocsModel::processTags()

```
mixed DocsModel::\DocsModel::processTags()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::processMethods()

```
mixed DocsModel::\DocsModel::processMethods()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::processMethod()

```
mixed DocsModel::\DocsModel::processMethod()($class, $method)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**
* $method **mixed**



### \DocsModel::getTypeUrl()

```
mixed DocsModel::\DocsModel::getTypeUrl()($type)
```





* Visibility: **protected**

#### Arguments

* $type **mixed**



### \DocsModel::processProperties()

```
mixed DocsModel::\DocsModel::processProperties()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::processProperty()

```
mixed DocsModel::\DocsModel::processProperty()($class, $property)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**
* $property **mixed**



### \DocsModel::getDocProperties()

```
mixed DocsModel::\DocsModel::getDocProperties()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::getDocUses()

```
mixed DocsModel::\DocsModel::getDocUses()($comment, $class)
```





* Visibility: **protected**

#### Arguments

* $comment **mixed**
* $class **mixed**



### \DocsModel::getDocAuthors()

```
mixed DocsModel::\DocsModel::getDocAuthors()($comment)
```





* Visibility: **protected**

#### Arguments

* $comment **mixed**



### \DocsModel::processComponentProperties()

```
mixed DocsModel::\DocsModel::processComponentProperties()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::processComponentProperty()

```
mixed DocsModel::\DocsModel::processComponentProperty()($class, $method)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**
* $method **mixed**



### \DocsModel::processComponentEvents()

```
mixed DocsModel::\DocsModel::processComponentEvents()($class)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**



### \DocsModel::processComponentEvent()

```
mixed DocsModel::\DocsModel::processComponentEvent()($class, $method)
```





* Visibility: **protected**

#### Arguments

* $class **mixed**
* $method **mixed**



### \DocsModel::tagParam()

```
mixed DocsModel::\DocsModel::tagParam()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::tagReturn()

```
mixed DocsModel::\DocsModel::tagReturn()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::tagVar()

```
mixed DocsModel::\DocsModel::tagVar()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::tagProperty()

```
mixed DocsModel::\DocsModel::tagProperty()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::tagSee()

```
mixed DocsModel::\DocsModel::tagSee()($object, $comment)
```





* Visibility: **protected**

#### Arguments

* $object **mixed**
* $comment **mixed**



### \DocsModel::isPropertyMethod()

```
mixed DocsModel::\DocsModel::isPropertyMethod()($method)
```





* Visibility: **protected**

#### Arguments

* $method **mixed**



### \DocsModel::isEventMethod()

```
mixed DocsModel::\DocsModel::isEventMethod()($method)
```





* Visibility: **protected**

#### Arguments

* $method **mixed**



### \DocsModel::getClassFiles()

```
mixed DocsModel::\DocsModel::getClassFiles()($basePath)
```





* Visibility: **protected**

#### Arguments

* $basePath **mixed**



### \DocsModel::isValidPath()

```
mixed DocsModel::\DocsModel::isValidPath()($path)
```





* Visibility: **protected**

#### Arguments

* $path **mixed**



### \DocsModel::findTargets()

```
mixed DocsModel::\DocsModel::findTargets()()
```





* Visibility: **protected**



### \DocsModel::check()

```
mixed DocsModel::\DocsModel::check()($sourceFiles)
```





* Visibility: **public**

#### Arguments

* $sourceFiles **mixed**



### \DocsModel::checkSource()

```
mixed DocsModel::\DocsModel::checkSource()($sourceFile)
```





* Visibility: **protected**

#### Arguments

* $sourceFile **mixed**


