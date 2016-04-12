**ast-cc** is an Abstract Syntax Tree compiler.  It will translate generalized tree specifications into C++ code.

The inspiration for this project was a lack of available and current tools to create a general Abstract Syntax Tree after completing a compiler class.  Despite days of searching, the only tools I found were specific to a particular source language or have not been maintained materially for years (treecc was only recompiled for each OS release, but has been static for years).

Thus, I set out to create a general "AST compiler" so that I would not have to hand-code one.  I wanted to leverage the class properties of C++ as my target source for now.  I feel that other target languages are in order, but will need help to properly emit code for them.

A couple of key features I wanted to be able to support right away:
* Create a class member without the code in line.  This member function would be hand-coded to the specification provided in the target language.  This would allow the compiler developer to write more complicated interface functions.
* I wanted to be able to support class attributes that were not initialized while the tree was being constructed, but rather used in the semantic phase.  An example of such an attribute would be a type for expressions, which would be populated during type-checking.
* I did not want to have embedded #defines that were read and populated from another file.  This construct was provided in the compiler class I recently complete and was difficult to follow.  Several times, I had to go looking for the right file with the right functions in it to complete a particular task.

So, the idea of ast-cc was born.

Updates with v0.1:
So, with the initial specification language, I found some significant limitations in what I could code.  As an example, I was not able to create static members for my attributes or methods.  In addition, I found that the use of the "$" character to be excessive and annoying.  Before I was able to get a reference solution operational, I felt it was time to change the specification language -- probably better to change it early anyway.