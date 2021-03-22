# Coding Standards: (Python)
## Naming Conventions

ASCII Compatibility

Identifiers used in the standard library is ASCII compatible. 

## Package and Module Names

We are using all-lowercase names for module names . Underscores can be used in the module name if necessary. 
Python packages will also have short, all-lowercase names but without underscores.

## Class Names

We will use Pascal Casing convention for naming classes.

## Type Variable Names

Names of type variables will normally use CapWords preferring short names.

## Exception Names


## Global Variable Names


Modules that are designed for use via from M import * will use the all mechanism to prevent exporting globals, or using the older convention of prefixing such globals with an underscore.
 
## Function and Variable Names

Function names will be lowercase, with words separated by underscores as necessary to improve readability.

Variable names follow the same convention as function names.

## Function and Method Arguments

We will use self for the first argument to instance methods. 
cls for the first argument to class methods.

## Method Names and Instance Variables

We will use the function naming rules: lowercase with words separated by underscores as necessary to improve readability.

Also one leading underscore only for non-public methods and instance variables.

To avoid name clashes with subclasses, we will use two leading underscores to invoke Python's name mangling rules.

## Constants

Constants will be defined on a module level and will be written in all capital letters with underscores separating words. Examples include MAX_OVERFLOW and TOTAL.

## Indentation

We will use 4 spaces per indentation level.

Continuation lines will align wrapped elements either vertically using Python's implicit line joining inside parentheses, brackets and braces, or using a hanging indent. When using a hanging indent the following will be considered; there will be no arguments on the first line and further indentation should be used to clearly distinguish itself as a continuation line.
 
## Pet Peeves

For avoiding extraneous whitespace in the following situations:

•	Immediately inside parentheses, brackets or braces.
•	Between a trailing comma and a following close parenthesis.
•	Immediately before a comma, semicolon, or colon



## Block Comments

. Each line of a block comment starts with a # and a single space (unless it is indented text inside the comment).

Paragraphs inside a block comment are separated by a line containing a single #.

## Example of Case Type
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Casing.jpg)


