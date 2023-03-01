# Coding Style Guide
A style guide for you to write a code for the project.

Our overarching goals are **conciseness**, **readability** and **simplicity**. Also, this guide is written to keep **Unity** in mind.

# Table of Contents
[Nomenclature](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#nomenclature)
[Namespaces](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#namespaces)
[Classes & Interfaces](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#classes--interfaces)
[Methods](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#methods)
[Fields](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#fields)
[Parameters](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#parameters--parameters)
[Delegates](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#delegates--delegates)
[Events](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#events--events)
[Misc](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#misc)
[Declarations](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#declarations)
[Access Level Modifiers](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#access-level-modifiers)
[Fields & Variables](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#fields--variables)
[Classes](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#classes)
[Interfaces](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#interfaces)
[Spacing](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#spacing)
[Indentation](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#indentation)
[Line Length](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#line-length)
[Vertical Spacing](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#vertical-spacing)
[Brace Style](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#brace-style)
[Switch Statements](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#switch-statements)
[Language](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#language)
[Copyright Statement](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#copyright-statement)
[Smiley Face](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#smiley-face)
[Credit](https://github.com/Lazzlax/VR_ADHD-Detection/wiki/Coding-Style#credits)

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
**AVOID**:
```ruby
string username, twitterHandle;
```
**PREFER**:
```ruby
string username;
string twitterHandle;
```

## Classes
Exactly one class per source file, although inner classes are encouraged where scoping appropriate.

## Interfaces
All interfaces should be prefaced with the letter I.

**AVOID**:
```
TilesSelector
```
PREFER:
```
ITilesSelector
```
## Spacing
Spacing is absolutely important for an easy read.

**AVOID**:
```ruby
class  Manna;
x = y+z;
Damage = damageArray[i +1];
```
**PREFER**:
```ruby
class Manna;
x = y + z;
Damage = damageArray[i+1];
```

## Indentation
Indentation should be done using tabs, not spaces.

## Line Length
Lines should be no longer than 100 characters long.

## Vertical Spacing
There should be exactly one blank line between methods to aid in visual clarity and organization. Whitespace within methods should separate functionality, but having too many sections in a method often means you should refactor into several methods.

# Brace Style
All braces get their own line as it is a C# convention:

**AVOID**:
```ruby
class MyClass
{
    void DoSomething()
    {
        if (someTest)
        {
          // ...
        }
        else
        {
          // ...
        }
    }
}
```
**PREFER**:
```ruby
class MyClass {
    void DoSomething() {
        if (someTest) {
          // ...
        } else {
          // ...
        }
    }
}
```
Conditional statements are always required to be enclosed with braces, irrespective of the number of lines required.

**AVOID**:
```ruby
if (someTest)
    doSomething();  

if (someTest) doSomethingElse();
```
**PREFER**:
```ruby
if (someTest) {
    DoSomething();
}  

if (someTest){
    DoSomethingElse();
}
```


# Switch Statements
Switch-statements come with default case by default. If the default case is never reached, be sure to remove it.

**AVOID**:
```ruby
switch (variable) {
    case 1:
        break;
    case 2:
        break;
    default:
        break;
}
```
**PREFER**:
```ruby
switch (variable) {
    case 1:
        break;
    case 2:
        break;
}
```


# Language
Use US English spelling.

**AVOID**:
```ruby
string colour = "red";
```
**PREFER**:
```ruby
string color = "red";
```
The exception here is MonoBehaviour as that's what the class is actually called.

# Copyright Statement
```
/*
 * Copyright (c) Pandonga Creatives
 * 
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this documentation files, to deal restriction, including without 
 * limitation the rights to use, copy, modify, merge, publish, distribute, 
 * sublicense, and/or sell copies of the Software, and to permit persons to 
 * whom the Software is furnished to do so.
 */
```

# Credits
This style guide is edited by [dhanualvi](https://github.com/dhanualvi) from [kertaskids](https://github.com/kertaskids).