# Overview

The goal of this tutorial is to learn how to use a few pre-built tools of ROSE to generate dot graphs of AST. AST stands for Abstract Syntax Tree, which is the internal tree representation of an input source code. Getting familiar with AST is the first step to develop program analysis and translation tools operating on AST. It is best to use programs that do not include header files as these will significantly increase the size of the tree and make it harder to understand. All example ASTs can be found in the [repo](https://github.com/chunhualiao/rose-ast). 

# Build/Install AST Tools

First you need to build the pdf generator and dot graph generators.

```
make -C $ROSE_BUILD/exampleTranslators/PDFGenerator install
make -C $ROSE_BUILD/exampleTranslators/DOTGenerator install
```

# Obtain Example Input Codes

Next clone and enter the rose-ast git repo.
```
git clone https://github.com/chunhualiao/rose-ast.git
cd rose-ast
```
You need to then change a script which sets the environment variables for using ROSE. Inside set.rose replace ROSE_INS’s value to be the ROSE install directory. Once the script has been changed source it to setup the rose environment.
```
vim set.rose
source ./set.rose
```
You can test if rose-compiler is in your path with the which command.
```
which rose-compiler
```
The command line above should generate an output like
```
/opt/install/rose_install/bin/rose-compiler
```
# Generate a simple dot graph for an input file

rose-ast already stores dot graphs and their pdf and png versions for a set of C/CPP/Fortran files. You can browse these files int the [repo](https://github.com/chunhualiao/rose-ast) or generate them yourself.

You can use make to clean up all previously generated graphs or to make them all again..
```
make distclean #To clean up all grphs
make all       #To generale all graphs
```
Generate a simple dot graph for func1.c using dotGenerator which. 
```
dotGenerator -c func1.c
```
# Generate a whole dot graph for an input file
A whole AST dot graph contains more information related to symbol tables, types, etc.
Generate a whole dot graph for func1.c using dotGeneratorWholeASTGraph. The result can be seen [here](https://github.com/chunhualiao/rose-ast/blob/master/func1.c_WholeAST.dot.pdf).
```
dotGeneratorWholeASTGraph -c func1.c
```
# Generator a pdf output of AST
Dot graphs cannot be easily visualized. So there is another tool to generate pdf file from large input files.
Generate a pdf output for class.cpp using pdfGenerator. The result can be found in the [repo](https://github.com/chunhualiao/rose-ast/blob/master/class.cpp.pdf)
```
pdfGenerator -c class.cpp
```
