# Searching AST
When using any of the methods of searching the AST It is usually a good idea to
* separate the searching step from the translation step so one search (traversal) can be reused by all sorts of translations.
* When designing the order of searching and translation, be careful about whether the translation will negatively impact the searching:
  * Avoid pre-order traversal, since you may end up modifying AST nodes to be visited later on, similar to the effect of iterator invalidation.
  * Use post-order, or reverse order of pre-order for your traversal, hooked up with translation.

### AST Query

Node query returns a list of AST nodes of the same type, which is often enough to do simple translations. The following code will generate a list of all nodes in the AST that are SgProgramHeaderStatement, then iterate over that list.
```c++ 
Rose_STL_Container<SgNode*> ProgramHeaderStatementList = NodeQuery::querySubTree (project,V_SgProgramHeaderStatement);
for (Rose_STL_Container<SgNode*>::iterator i = ProgramHeaderStatementList.begin(); i != ProgramHeaderStatementList.end(); i++)
{
    SgProgramHeaderStatement* ProgramHeaderStatement = isSgProgramHeaderStatement(*i);
    ...
}
```

### AST Traversal

The AST traversal walks through the whole AST using different orders (pre-order or post order). Post-order traversal is recommended to avoid modifying things the traversal will hit later on (similar problem as iterator invalidation in C++). The AST traversal gives visit() functions to hook up your translation functions. A switch can be used for handling different types of AST node.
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

int main ( int argc, char* argv[] ){
    SgProject* project = frontend(argc,argv);
    f2cTraversal exampleTraversal;
    exampleTraversal.traverseInputFiles(project,preorder);
}
```

### AST Iterator
The Rose AST iterator will traverse the tree rooted at the specified node using a preorder traversal.
```c++
SgProject* project = frontend(argc,argv);
RoseAst ast(project);
for(RoseAst::iterator i = ast.begin(); i != ast.end(); ++i) {
  if(SgProgramHeaderStatement* headerStatement = isSgProgramHeaderStatement(*i)) {
    ...
  }
}
```

# Skip Header Files
Often times, you are only interested in searching through a user's code, and not include the header files or compiler generated code when searching the AST. You can use the following code to determine if the source of the an AST node was the user's code.
```c++
bool isUserNode(SgNode* node){
      //check if header file
      string filename= node->get_file_info()->get_filename();
      string suffix = StringUtility ::fileNameSuffix(filename);
      if (suffix=="h" ||suffix=="hpp"|| suffix=="hh"||suffix=="H" ||suffix=="hxx"||suffix=="h++" ||suffix=="tcc") return false;

      // also check if it is compiler generated, mostly template instantiations. They are not from user code.
      if (node->get_file_info()->isCompilerGenerated() ) return false;

      // check if the file is within include-staging/ header directories
      if (insideSystemHeader(node)) return false;

      return true;
}
```