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