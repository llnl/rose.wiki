Translator basically converts one AST to another version of AST. The translation process may add, delete, or modify the information stored in AST. 

## Overview

A ROSE-based translator usually has the following steps

* Search for the AST nodes you want to translate.
* Perform the translation action on the found AST nodes. This action can be one of two major variants
  * Updating the existing AST nodes
  * Creating new AST nodes to replace the original ones. This is usually cleaner approach than patching up existing AST and is better supported by SageBuilder and SageInterface functions.
  * Deep copying existing AST subtrees to duplicate the code. May expression subtrees should not be shared. So deep copy them is required to get the correct AST.
  * Optionally update other related information for the translation.

## First Step

Get familiar with the ASTs before and after your translation. So you know for sure what your code will deal with and what AST you code will generate.

The best way is to prepare simplest sample codes and carefully examine the whole dot graphs of them.

More details for visualize AST are available at [How to visualize AST](https://github.com/rose-compiler/rose/wiki/How-to-visualize-AST).

## Identity Translator

To make a translator you'll need to call ::frontend (Frontend) to obtain a SgProject node of an AST, then transform the AST as you see fit (Midend), then call ::backend (Backend) to generate new code. All node classes start with the letters "Sg" (short for "Sage"), and the base class SgNode. 

The following code will compile the code specified on the command line then run the backend the build an executable and the "new" source code made with no transformations.

```c++
// Example ROSE Translator: used for testing ROSE infrastructure

#include "rose.h"

int main( int argc, char * argv[] ) 
   {
  // Initialize and check compatibility. See Rose::initialize
     ROSE_INITIALIZE;

  // Build the AST used by ROSE
     SgProject* project = frontend(argc,argv);

  // Run internal consistency tests on AST
     AstTests::runAllTests(project);

  // Insert your own manipulation of the AST here...

  // Generate source code from AST and call the vendor's compiler
     return backend(project);
}
```

The following code is the original source code and the Rose generated source.
```c++
// Example input file for ROSE tutorial
#include <iostream>
// Main function int main()

typedef float Real;

int main( )
{
  int x=0;
  bool value = false ;

  for (int i=0; i < 4; i++) {
    int x;
  }

  return 0;
}
```
```c++
// Example input file for ROSE tutorial
#include <iostream>
// Main function int main()
typedef float Real;

int main( )
{
  int x = 0;
  bool value = false;
  for (int i = 0; i < 4; i++) {
    int x;
  }
  return 0;
}
```

While the code is not identical the generated source code is a close reproduction.
## Searching for the AST node

It is usually a good idea to

* separate the searching step from the translation step so one search (traversal) can be reused by all sorts of translations.
* When design the order of searching and translation, be careful about if the translation will negatively impact on the searching
  * Avoid pre-order traversal since you may end up modifying AST nodes to be visited later on, similar to the effect of iterator invalidation.
  * Use post-order, or reverse order of pre-order for your traversal hooked up with translation

There are multiple ways to find things you want to translate in AST. 

### AST Query

Via AST Query: Node query returns a list of AST nodes in the same type which is often enough to simple translations. The following code will generate a list of all nodes in the AST that are SgProgramHeaderStatement.
```c++ 
Rose_STL_Container<SgNode*> ProgramHeaderStatementList = NodeQuery::querySubTree (project,V_SgProgramHeaderStatement);
for (Rose_STL_Container<SgNode*>::iterator i = ProgramHeaderStatementList.begin(); i != ProgramHeaderStatementList.end(); i++)
{
    SgProgramHeaderStatement* ProgramHeaderStatement = isSgProgramHeaderStatement(*i);
    ...
}
```

### AST Traversal

Through AST traversal: walks through whole AST using different orders (pre-order or post order). Post-order traversal is recommended to avoid modifying things the traversal will hit later on (similar problem as iterator invalidation in C++)
The AST traversal gives visit() functions to hook up your translation functions. A switch statement is can be used for handling different types of AST node.
```c++
class f2cTraversal : public AstSimpleProcessing
{
  public:
    virtual void visit(SgNode* n);
};

void f2cTraversal::visit(SgNode* n)
{
  switch(n->variantT())
  {
    case V_SgSourceFile:
      {
        SgFile* fileNode = isSgFile(n);
        translateFileName(fileNode);
      }
      break;
    case V_SgProgramHeaderStatement:
      {
        ...
      }
      break;
    default:
      break;
  }
}
```

### AST Iterator
The Rose AST iterator will traverse the tree rooted at the specified node.
```c++
RoseAst ast(project);
for(RoseAst::iterator i = ast.begin(); i != ast.end(); ++i) {
  if(SgProgramHeaderStatement* headerStatement = isSgProgramHeaderStatement(*i)) {
    ...
  }
}
```