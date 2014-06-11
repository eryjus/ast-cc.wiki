# Specification Types
There are 4 basic specifications that are defined for ast-cc.  These are:

* Classes
* Attributes
* Functions
* Factories

These 4 specifications will define an Abstract Syntax Tree node and its operations.

The following symbols have special meaning to ast-cc and are utilized in the ast-cc source.  In order to eliminate confusion with target language constructs, most of these symbols or keywords begin with a '$' character.  These keywords are:
* $class
* $inherits
* $abstract
* $type
* $name
* $no-inlines
* $no-init
* $func
* $spec
* $external
* $virtual
* $factory

## Class Specifications
A $class specification will define a node of the Abstract Syntax Tree.  A $class is parsed with the following rule:

> _class_ := **$class** **'('** _name_ **')'** ( **$inherits** **'('** _parent_ **')'** )? ( **$abstract** )? **'${'** _features_+ **'$}'**

> _feature_ := _attr_ | _func_ | _factory_

* **$class** specifies the beginning of a class or AST node specification.  The body of the specification is contained between '${' and '$}' symbols.
* **$inherits** (in a $class specification) indicates that the class (AST node) is a subclass of the class specified in the $inherits clause.  A $class named "name" with an inherited class names "parent" will generate the following C++ code:

```C++
    class name : public parent {
    }
```

* **$abstract** (in a $class specification) indicates that the class will not be instantiated directly.  As a result, a factory function will not be created.
* _name_ specifies a class name.  This name will be emitted directly without any semantic checking for the target language.
* _parent_ specifies a parent class name.  This name will be emitted directly without any semantic checking for the target language.
* _attr_ specifies a **$class** attribute.
* _func_ specifies a **$class** method.
* _factory_ specifies a factory return type of a **$class**.

## Attribute Specifications
An $attr specification will define an attribute of a $class specification.  $attr specifications are parsed with the following rule:

> _attr_ := **$attr** **$type** **'('** _type_ **')'** **$name** **'('** _name_ **')'** ( **'='** ( **$no-inlines** | **$no-init** **'('** _init_ **')'** )* )?

* **$type** and its operand _type_ specify the attribute type.  This _type_ will be emitted directly to the target source without any semantic checking for the target language.
* **$name** and its operand _name_ specify the attribute name.  This _name_ will be emitted directly to the target source without any semantic checking for the target language.
An attribute of type "type" and name "name" will generate the following code by default:

```C++
    protected:
        type name;
    
    public:
        virtual type Get_name(void) const { return name; }
        virtual void Set_name(type __val__) { name = __val__; }
```

* **$no-inlines** specifies that ast-cc will not generate inline access methods.  In other words, no public access to the attribute.
* **$no-init** with is specified init value will not generate a formal parameter for initialization in the _factory_ method.  Instead, the attribute will be initialized to the value specified in _init_.  _init_ will be emitted directly to the target source without any semantic checking for the target language.

## Function Specification
A $func specification will define a class method for the ast-cc class node.  $func specifications are parsed with the following rules:

> _func_ := **$func** **$spec** **'('** _spec_ **')'** **'='** ( **$external** | **$virtual** | _code_ )
> _code_ := **'{'** _block-of-code_ **'}'**

* $spec specifies the formal part of a method declaration in its entirety (less any terminator like a ';' character).  _spec_ will be emitted directly to the target source without any semantic checking for the target language.
* $external specifies that the implementation of the method will not appear in this source, but will instead be implemented separately in the target source language (or compatible).
* $virtual specifies that the function is a pure virtual function (or abstract function if you prefer).  Keep in mind that this will also likely mean you will not be able to create an instance of this class node directly.
* _code_ is a block of code directly emitted to the target source file.  It includes the opening and closing **'{'** and **'}'** brackets, which are also emitted to the target source file.  This code is emitted directly without any lexical, syntax, or semantic checking for the target source language.

## Factory Specification
A **$factory** specification will define the return type of the empty method and the factory method.  Typically, this is used in conjunction with **$inherits** to specify the type of the super-class.  The following rules is used to parse a $factory clause:

> _factory_ := **$factory** **'('** _name_ **')'**

* $factory and the associated _name_ specify the super-class that a factory function or empty function will return.  In the case that a $factory specification is omitted, then the return types for these functions is the class itself.