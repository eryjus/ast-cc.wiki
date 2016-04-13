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
While the Declaration Section will in reality define empty nodes with no attributes and no methods, these nodes are not particularly useful without adding attributes and methods.  The Definition Section is used to further define the attributes and methods that will make the resulting node far more useful in a compiler.

There are 2 types of definitions that can occur in this section:
* Attributes
* Methods

### Attribute Definitions
Attributes are bits of information that are to be tracked and maintained in the node type.  By default, attributes will also generate in-line access methods automatically that will Get_ and Set_ the attribute.

Attributes can be defined as the following rules:
> _attrspecifier ::= ( **_private_** | **_protected_** | **_public_** | **_static_** | **_noinlines_** )

> _attribute_ ::= **_attr_** _nodename_ **'::'** _attrname_ **':'** _typename_ _attrspecifier_* ( **_noinit_** **'('** _initvalue_ **')'** )? **';'** 

for _attrspecifier_, only one of **_private_**, **_protected_**, or **_public_** can be specified and if omitted, **_private_** is the default access privilege.  **_static_** is used to specify a static attribute (a single attribute storage location across all instances).  **_nolines_** is used to disable the default access method generation.

When **_noinit_** is specified, then there will be no initialization parameter for the Factory() method and the default value for the attribute will be taken from the value specified in parenthesis.  This value may be a function call that returns the proper initialization value, such as `Expression::Empty()`.

### Method Definitions

***
For v0.0 Source API documentation, see [v0.0 Source API](https://github.com/eryjus/ast-cc/wiki/v0.0-Source-API)