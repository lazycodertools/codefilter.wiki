# Introduction

Views define what code elements appear in search results. 

View description should answer three questions: 

1. What code elements are **selected**?
2. Is any **condition** applied to these elements? 
3. Are any nested elements **excluded**? 

>For example: 
>
>View: _static class declarations_.
>
>Selected: class name, modifiers and inheritance.
>
>Condition: static classes only.
>
>Excluded: class attributes, documentation comments and members.

# Types of views

**Plain syntax** views based on a single code element. 

>Such as _comments_ or _strings_.

**Aggregates** of other views. 

>_type declarations_ view aggregates classes, structs, interfaces, enums, delegates and records.

**Refinements** achieved by adding a condition.

>_static constructors_ view refines _constructors_.

**Exclusions** of nested elements. 

>_public members_ view shows all code lines but excludes any non-public types and members. 

# How results are displayed

There are currently two ways view results are shown: 

Most views show results **grouped by files**. 

You can control whether file names are displayed or not, by typing '=+files' or '=-files'
 
or by using a context menu on the search description. 

'File Name Options' setting controls whether just a file name or a path is displayed. 

Some view's results are **grouped by code elements** when identical results are expected to be found in multiple files. 

These views are: all views ending with _names_ (such as _class names_), _namespaces_, _usings_, _regions_

# List of all views

Type and type members views can be divided in three groups: Names, Declarations and Code. 

* Views ending with _**names**_ show just a name of a type, no conditions applied. 

* Views ending with _**declarations**_ show type declarations without documentation comments, attributes or members. 

* Views ending with _**code**_ show all the code of the corresponding type or the type member. 

## Type views 

_type names_ - aggregate of type names

_type declarations_ - aggregate of type declarations 

_types and namespaces_ - all code lines excluding type members, using statements, regions, preprocessor directives and disabled code. 

### Class 

_class names_

_class declarations_

_abstract class declarations_

_static class declarations_

### Struct 

_struct names_

_struct declarations_

_structs code_

### Interface

_interface names_

_interface declarations_

_interface code_

### Enum

_enum names_

_enum declarations_

_enums code_

### Delegate 

_delegate names_

_delegate declarations_

_delegates code_

### Record 

(class and struct records are not separated)

_record names_

_record declarations_

_records code_ 

## Type members views 

_static members_ - aggregate of static member declarations.

_public members_ - all code lines with non-public types and members excluded.

_public internal members_ - all code lines with non-public and non-internal types and members excluded.

_public internal protected members_ - all code lines with private types and members excluded.

### Constructors 

_constructor declarations_

_constructors code_ 

_static constructors_ - static constructor declarations.

### Methods 

_abstract methods_ - abstract method declarations.

_async methods_ - async method declarations.

_method declarations_

_method names_

_methods code_ 

_static methods_ - static method declarations.

### Operators 

_operator declarations_

_operators code_

### Fields 

_field declarations_

_field names_

_fields code_

_static fields_ - static field declarations.

### Properties 

_properties code_

_property declarations_

_property names_

_static properties_ - static property declarations.

### Indexers 

_indexer declarations_

_indexers code_

### Events 

_event declarations_

_event names_

_events code_

_static events_ - static event declarations.

## Statements views 

_using statements_ 

_try catch_

_throws_ 

_returns_ 

## Expression views 

_assignments_ 

_cast expressions_ 

_lambdas_ 

_new_ 

_query expressions_ - linq queries 

## Strings 

_strings_ - all strings literals

_interpolated strings_ - in case of nested interpolated strings the top-level string, includes verbatim interpolated strings

_verbatim strings_ 

## Comments 

_comments_ - includes documentation comments also

_documentation comments_

## Local variables

_local variable names_

_local variables_

## IDE related 

_breakpoints_ - list of all defined breakpoints

_syntax errors_ - list of syntax errors (due to background compilation, on large project can generate temporary false positive results)

## Other views

_attributes_ - all attribute usages.

_code blocks_ - any blocks of code between curly braces.

_preprocessor directives_ 

_disabled text_ - code disabled due to preprocessor directives

_regions_ 

_usings_ - using declarations including aliases

_text_ - all lines of code