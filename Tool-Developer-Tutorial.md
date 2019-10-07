This tutorial will go through a few basic ROSE based tools to demonstrate important parts of ROSE tool development.

# Identity Translator
The IdentityTranslator is the most basic ROSE based tool. The primary purpose of this tool is test ROSE and to demonstrate how ROSE transformed code differs from original source code. The code can be seen below and is located in the ROSE repository at `${ROSE_SRC}/tutorials/identityTranslator.C`.

```c++
#include "rose.h"

int main( int argc, char * argv[] ){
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
A few important things to notice about the code:
* The inculde file `rose.h` is a large header file containing all ROSE includes.
* The line `SgProject* project = frontend(argc,argv);` is what builds the entire AST with a SgProject node serving as root. Both argc and argv are passed to the call of frontend so that any command line arguments passed to the tool are relayed to the compiler.
* The function `AstTests::runAllTests(project);` can be run before or after any transformations to ensure the AST remains valid.
* When transforming code the call `backend(project)` generates source code based on the AST and calls the backend compiler. If you are writing an analysis tool this call is not necessary.

The IdentityTranslator can be used as a staring point for developing most tools by adding any transformation or analysis before the call to `backend`.

# Print Scope Information
This analysis tool will traverse the AST and print out the scope information for nodes that have scope, [SgStatement](http://rosecompiler.org/ROSE_HTML_Reference/classSgStatement.html) and [SgInitializedName](http://rosecompiler.org/ROSE_HTML_Reference/classSgInitializedName.html). The code can be seen below and is located in the ROSE repository at `${ROSE_SRC}/tutorials/scopeInformation.C`.
```c++
#include "rose.h"

class visitorTraversal : public AstSimpleProcessing{
    public:
        virtual void visit(SgNode* n);
};

void visitorTraversal::visit(SgNode* n){
    // There are two types ir IR nodes that can be queried for scope: SgStatement and SgInitializedName
    SgStatement* statement = isSgStatement(n);
    if (statement != NULL){
        SgScopeStatement* scope = statement->get_scope();
        ROSE_ASSERT(scope != NULL);
        printf ("SgStatement       = %12p = %30s has scope = %12p = %s (total number = %d) \n",
        statement,statement->class_name().c_str(),
        scope,scope->class_name().c_str(),(int)scope->numberOfNodes());
    }

    SgInitializedName* initializedName = isSgInitializedName(n);
    if (initializedName != NULL){
        SgScopeStatement* scope = initializedName->get_scope();
        ROSE_ASSERT(scope != NULL);
        printf ("SgInitializedName = %12p = %30s has scope = %12p = %s (total number = %d)\n",
        initializedName,initializedName->get_name().str(),
        scope,scope->class_name().c_str(),(int)scope->numberOfNodes());
    }
}

int main ( int argc, char* argv[] ){
    ROSE_INITIALIZE;

    SgProject* project = frontend(argc,argv);
    ROSE_ASSERT (project != NULL);

    // Build the traversal object
    visitorTraversal exampleTraversal;

    // Call the traversal starting at the project node of the AST
    exampleTraversal.traverseInputFiles(project,preorder);

    printf ("Number of scopes (SgScopeStatement) = %d \n",(int)SgScopeStatement::numberOfNodes());
    printf ("Number of scopes (SgBasicBlock)     = %d \n",(int)SgBasicBlock::numberOfNodes());

    return 0;
}
```
### Tree Traversal
This tool uses the tree traversal mechanism in ROSE to process the AST. To define what should be done on this traversal we create our own subclass of [AstSimpleProcessing](http://rosecompiler.org/ROSE_HTML_Reference/classAstSimpleProcessing.html) and override the visit method. 
```c++
class visitorTraversal : public AstSimpleProcessing{
    public:
        virtual void visit(SgNode* n);
};
```
When a traversal is performed on the tree the visit method will be called on each node in the tree, which we can then use to perform our analysis.

```c++
void visitorTraversal::visit(SgNode* n){
    // There are two types ir IR nodes that can be queried for scope: SgStatement and SgInitializedName
    SgStatement* statement = isSgStatement(n);
    if (statement != NULL){
        SgScopeStatement* scope = statement->get_scope();
        ROSE_ASSERT(scope != NULL);
        printf ("SgStatement       = %12p = %30s has scope = %12p = %s (total number = %d) \n",
        statement,statement->class_name().c_str(),
        scope,scope->class_name().c_str(),(int)scope->numberOfNodes());
    }
    ...
}
```
For each node the visit method checks if the node is a [SgStatement](http://rosecompiler.org/ROSE_HTML_Reference/classSgStatement.html) by using the function `isSgStatement(SgNode* node)`. This function returns the [SgNode](http://rosecompiler.org/ROSE_HTML_Reference/classSgNode.html) pointer cast to a [SgStatement](http://rosecompiler.org/ROSE_HTML_Reference/classSgStatement.html). A method for doing the appropriate casting exists for all nodes. The visitor then checks if the node is not null, meaning it is a [SgStatement](http://rosecompiler.org/ROSE_HTML_Reference/classSgStatement.html). It then gets the information about the scope and prints out the information about the node and scope. This same process is then repeated for [SgInitializedName](http://rosecompiler.org/ROSE_HTML_Reference/classSgInitializedName.html).

### Begin Traversal
```c++
    visitorTraversal exampleTraversal;
    exampleTraversal.traverseInputFiles(project,preorder);
```
To begin the traversal first create an instance of the traversal object then call its method traverseInputFiles. This method takes the AST to search and the order to search it in, preorder or postorder.

# Build Function Calls
This transformation tool expands on the Identity Translator to insert a function call before the return statement and can be found in the ROSE repository at `${ROSE_SRC}/tests/nonsmoke/functional/roseTests/astInterfaceTests/buildFunctionCalls.C`. The [SageInterface](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageInterface.html) namespace is used to locate elements and modify the AST and the [SageBuilder](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageBuilder.html) namespace is used to build the AST.
```c++
#include "rose.h"
#include <iostream>
using namespace std;
using namespace SageInterface;
using namespace SageBuilder;

int main (int argc, char *argv[]){
    SgProject *project = frontend (argc, argv);

    // insert header
    SgGlobal* globalscope = getFirstGlobalScope(project);
    insertHeader("inputbuildFunctionCalls.h",PreprocessingInfo::after,false,globalscope);

    // go to the function body
    SgFunctionDeclaration* mainFunc= findMain(project);
    SgBasicBlock* body= mainFunc->get_definition()->get_body();
    pushScopeStack(body);

    // void foo(int p_sum)
    SgType* return_type = buildVoidType();
    SgVarRefExp* arg1 = buildVarRefExp(SgName("p_sum"));//type is inferred from symbol table
    SgExprListExp* arg_list = buildExprListExp();
    appendExpression(arg_list,arg1);
    SgExprStatement* callStmt1 = buildFunctionCallStmt(SgName("foo"),return_type, arg_list);

    // insert before the last return statement
    SgStatement* lastStmt = getLastStatement(topScopeStack());
    insertStatement(lastStmt,callStmt1); 
    popScopeStack();

    AstPostProcessing(project);
    AstTests::runAllTests(project);

    return backend (project);
}
```
### Insert Header
```c++
SgGlobal* globalscope = getFirstGlobalScope(project);
insertHeader("inputbuildFunctionCalls.h",PreprocessingInfo::after,false,globalscope);
```
The first transformation is to insert the header file where the inserted function will come from. This is done using [SageInterface](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageInterface.html), first to find the scope that the header should be inserted into then to insert the new header after the previous headers for that scope.

### Locate function
```c++
SgFunctionDeclaration* mainFunc= findMain(project);
SgBasicBlock* body= mainFunc->get_definition()->get_body();
pushScopeStack(body);
```
Before a new part of the AST can be built the scope must be acquired. In this case we use the body of the main method but there are many other [SgScopeStatements](http://rosecompiler.org/ROSE_HTML_Reference/classSgScopeStatement.html) that can be used. We first use [SageInterface](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageInterface.html) to get the [SgFunctionDeclaration](http://rosecompiler.org/ROSE_HTML_Reference/classSgFunctionDeclaration.html) for main then use that to get the [SgFunctionDefinition](http://rosecompiler.org/ROSE_HTML_Reference/classSgFunctionDefinition.html) then the [SgBasicBlock](http://rosecompiler.org/ROSE_HTML_Reference/classSgBasicBlock.html) that is the body of the method. The body is then pushed onto the [SageBuilder](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageBuilder.html) scope stack which is used to determine the current context of what is being built.

### Build Function Call
```c++
SgType* return_type = buildVoidType();
SgVarRefExp* arg1 = buildVarRefExp(SgName("p_sum"));//type is inferred from symbol table
SgExprListExp* arg_list = buildExprListExp();
appendExpression(arg_list,arg1);
SgExprStatement* callStmt1 = buildFunctionCallStmt(SgName("foo"),return_type, arg_list);
```
The next step is to build the new sub tree to insert into the AST. [SageBuilder](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageBuilder.html) has functions that build the elements of the AST then link them appropriately for the current scope at the top of the scope stack. In order to build a function call we need the function name, return type and the argument list. Names can be created by using the constructor for [SgName](http://rosecompiler.org/ROSE_HTML_Reference/classSgName.html). To get the return type we need to call a function in [SageBuilder](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageBuilder.html) to get the type object for the current scope. In ROSE [SgType](http://rosecompiler.org/ROSE_HTML_Reference/classSgType.html) objects are support nodes that are shared across the tree which allows for easy comparison. Building the function parameters starts with building a [SgVarRefExp](http://rosecompiler.org/ROSE_HTML_Reference/classSgVarRefExp.html) then adding that to an empty [SgExprListExp](http://rosecompiler.org/ROSE_HTML_Reference/classSgExprListExp.html). Finally the [SgExpressionStmt](http://rosecompiler.org/ROSE_HTML_Reference/classSgExprStatement.html) for the function call is built.

### Insert Statement
```c++
SgStatement* lastStmt = getLastStatement(topScopeStack());
insertStatement(lastStmt,callStmt1); 
popScopeStack();
```
Now that the statement has been built we can use [SageInterface](http://rosecompiler.org/ROSE_HTML_Reference/namespaceSageInterface.html) to add it to the existing tree. First we look at the top of the scope stack and look for the final statement in that scope. Then we use the last statement as a location to insert our built AST. Now that we have finished building and inserting our statement we can pop the scope we were using off the stack.

### Final Steps
```c++
AstPostProcessing(project);
AstTests::runAllTests(project);
return backend (project);
```
Now that the transformed AST has been built you need to run the post processing and tests which will update attributes and test to ensure that the AST is still correct. The final step is to pass the transformed AST to the backend compiler which will do final compilation and output the transformed source code saved in a file named rose_*.