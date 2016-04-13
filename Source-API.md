# AST Specifications
An ast-cc specification file is conventionally suffixed by ".ast".  However, there is no rule that requires this file name suffix -- it is merely a recommendation.

ast-cc specification files are broken into 3 sections, each section separated by the **'%%'** token.  The first section is a _Declaration Section_.  In this section, all of the external types are declared, the node types are declared, and any additional required language-specific include files are declared.

The second section is the _Definitions Section_.  In this section, each component of the nodes, be they attributes or methods, are defined.  This section will therefore complete the definition of the AST nodes.

The third and final section is optional (as is the **'%%'** token separating the second and third sections).  Everything following the **'%%'** token is copied to the target file (currently hard-coded as "ast-nodes.hh").

> _specification-file_ := _declarations_ **'%%'** _definitions_ ( **'%%'** _copycode_ )?

## Comments
Comments are allowed throughout the specification file.  All comments begin with **'//'** and continue to the end of the line.  A comment may begin at any point in a specification line.  C-style or multi-line comments (delimited by **'/*'** and **'*/'**) are not supported.

## **Common** Node Type
ast-cc predefines the Common node type and any node type that is defined in this section what does not have an inherited node type is inherited from Common.  The default definition of the Common Node type is simply:
`node Common abstract;`
It has no default attributes and no default methods.  Since it is abstract, there is no way to create a object of this node directly.

The Common node is created automatically and there is no way to disable its creation.

## Declaration Section
The purpose of the declaration section is to make sure that all components required for the AST nodes are known to the ast-cc compiler, whether they be simple type names for the target language or node types themselves.

There are 3 basic specifications that can appear in the Declaration Section: 
* _typedeclaration_
* _includedeclaration_
* _nodedeclaration_

### Types in the Declarations Section
ast-cc must be made aware of all types that will be used as node attribute types, node method return types, and mode method parameter types.  Any type that is not declared to the ast-cc compiler will cause errors to be issues based on these types.  No facility is made to internally predefine the standard types of the target language.

Type declarations occur as follows:
> _typedeclaration_ ::= **type** _typename_ **';'**

Each _typename_ must be unique and cannot duplicate any node name.  When generating code for the target language, these are not converted to pointers to the type.  Therefore, a Symbol object that needs a pointer or reference type, must be defined externally as it own _typename_, such as `typedef Entry *Symbol;` and then declared to ast-cc with `type Symbol;`.  These typedefs would be added into an include file and included in the ast specification file with an _includedeclaration_.

### Include files in the Declaration Section
It is possible that several types will be used that are not defined in the specification file but rather are structured types defined in the target compiler source files and used throughout the rest of the compiler process.  By way of examples, these may be string tables and/or symbol tables.

By adding include file specifications into the declaration section, these types can be introduced into the target source file.  There is no limit to the number of include files that can be added.  The specification is as follows:
> _includespecification_ ::= **include** _filename_ **';'**

The _filename_ specification needs to be decorated as defined by the target language rules.  For example, bracketing the _filename_ with **"** characters is required for C++ (or **'<'** and **'>'** for the C++ standard compiler include files).

### Node Declarations
Nodes are the heart of the ast-cc compiler specification file.  All nodes must be declared in this section, including inheritance when specified for any node.  Node types all must be unique and cannot duplicate any declared type.

Node Declarations following the following rules:
> _nodedeclaration_ ::= **_node_** _nodename_ ( **':'** _inheritednode_ ( **_abstract_** )? )? **';'**

_nodename_ must be unique among all declared nodes and types.  _inhertednode_ must be already defined as a node or type, or an error will be reported.

Each node that is not **_abstract_** will have the following attributes:
* If an inherited node is not specified, then the node is inherited from Common by default.
* Each node has an enumerated type value that can be used to determine the actual node type.  The method that will return this value is `_GetType();`.
* Each node has a method that will return a string value of the node type.  The method that will return this string value is `_GetTypeString();`.
* Each node has a Factory method that will instantiate an object of the node type.

When the **_abstract_** keyword is used, it specifies that the node type cannot be instantiated (there cannot be an object of this type), but other types can be derived from this type.  It also has other important changes to the resulting node definition.
* The _GetType() method is defined as a purely virtual method.
* The _GetTypeString() method is defined as a purely virtual method.
* No Factory() function will be generated.

Note that circular inheritance is not supported.  However, since all the declarations are declared prior to attribute definitions, the node attributes can be of any known type or node (see the Definitions Section).

## Definition Section

### Attribute Definitions

### Method Definitions

***
_**The following API documentation is from v0.0 and is included here for historical reasons.**_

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