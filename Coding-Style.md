# Coding Style Guide
A style guide for you to write a code for the project.

Our overarching goals are **conciseness**, **readability** and **simplicity**. Also, this guide is written to keep **Unity** in mind.

# Table of Contents


# Nomenclature
On the whole, naming should follow C# standards.

## Namespace
Namespaces are all **PascalCase**, multiple words concatenated together, without hyphens ( - ) or underscores ( _ ). The exception to this rule are acronyms like GUI or HUD, which can be uppercase:

**AVOID**:

```
com.adefagia.tbgame.UI.timer
```

**PREFER**:

```
Adefagia.TBGame.UI.Timer
```

## Classes & Interfaces
Classes and interfaces are written in **PascalCase**. For example `TilesSelector`.

## Methods
Methods are written in **PascalCase**. For example `MethodName()`.

## Fields
All non-static fields are written **camelCase**. Per Unity convention, this includes public fields as well. Except for private.
For example:

```ruby
public class MyClass {
    public int publicField;
    int packagePrivate;
    private int _myPrivate;
    protected int myProtected;
}
```

**AVOID**:

```ruby
private int myPrivateVariable
```

**PREFER**:

```ruby
private int _myPrivateVariable
```

Static fields are the exception and should be written in **PascalCase**:

```ruby
public static int TheAnswer = 42;
```

## Properties
All properties are written in **PascalCase**. For example:

```ruby
public int PageNumber {
    get { return pageNumber; }
    set { pageNumber = value; }
}
```
##  Parameters

Parameters are written in **camelCase**.

**AVOID**:

```ruby
public void DoSomething(Vector3 Location)
```

**PREFER**:

```ruby
public void DoSomething(Vector3 location)
```

Single character values are to be avoided except for temporary looping variables.

## Actions
Actions are written in **PascalCase**. For example:
```ruby
public event Action<int> ValueChanged;
```
## Misc
In code, acronyms should be treated as words. For example:

**AVOID**:
```
XMLHTTPRequest
String URL
findPostByID
```
**PREFER**:
```
XmlHttpRequest
String url
findPostById
```

# Declarations
## Access Level Modifiers
Access level modifiers should be explicitly defined for classes, methods and member variables.

## Fields & Variables
Prefer single declaration per line.