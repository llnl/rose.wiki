```
[liao6@tux453 rose-agile]$ gdb -args rose-compiler -c main.c
...
For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from rose-compiler...done.
(gdb) r
Starting program: /home/liao6/workspace/rose/installed/bin/rose-compiler -c main.c
...
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib64/libthread_db.so.1".
[Detaching after fork from child process 1817716]
[Inferior 1 (process 1817412) exited normally]

(gdb) b main
Breakpoint 1 at 0x413224: file ../../src/rose-compiler.C, line 9.
(gdb) r
Starting program: /home/liao6/workspace/rose/installed/bin/rose-compiler -c main.c

[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib64/libthread_db.so.1".

Breakpoint 1, main (argc=3, argv=0x7fffffffa5e8) at ../../src/rose-compiler.C:9
9         ROSE_INITIALIZE;
(gdb) n
10        std::vector<std::string> args(argv, argv+argc);
(gdb) 
37        SgProject * project = args.size() > 1 ? frontend(args) : new SgProject(); // TODO this behavior should be part of ::frontend(std::vector<std::string> const &)
(gdb) 
39        auto status = backend(project);

(gdb) p SageInterface::printAST2TextFile(project,"main.c.AST.txt",false)
$1 = void

# switch to bash shell, view the generatedAST.txt file, find the non-defining declaration associated with main()


(gdb) p ((SgFunctionDeclaration*)(0x7fffe8b2b2c8))->class_name()
$2 = {static npos = 18446744073709551615, _M_dataplus = {<std::allocator<char>> = {<__gnu_cxx::new_allocator<char>> = {<No data fields>}, <No data fields>}, _M_p = 0x1152b30 "SgFunctionDeclaration"}, _M_string_length = 21, {
    _M_local_buf = "\025\000\000\000\000\000\000\000?\244\377\377\377\177\000", _M_allocated_capacity = 21}}

(gdb) p ((SgFunctionDeclaration*)(0x7fffe8b2b2c8))->get_file_info()
$3 = (Sg_File_Info *) 0x7fffe9b3fc90

(gdb) p ((SgFunctionDeclaration*)(0x7fffe8b2b2c8))->get_file_info()->display()
Inside of Sg_File_Info::display() of this pointer = 0x7fffe9b3fc90 
     isTransformation                      = false 
     isCompilerGenerated                   = false 
     isOutputInCodeGeneration              = true (output in code generator) 
     isShared                              = false 
     isFrontendSpecific                    = false 
     isSourcePositionUnavailableInFrontend = true (source position unavailable in frontend) 
     isCommentOrDirective                  = false 
     isToken                               = false 
     isDefaultArgument                     = false 
     isImplicitCast                        = false 
     (computed) filename = NULL_FILE 
     (computed) line     = 0  column = 0 
     (computed) physical_file_id    = -2 = NULL_FILE 
     (internal) physical_file_id    = -2 = NULL_FILE 
     (internal) physical_file_id    = -2 = NULL_FILE 
     (computed) physical_line       = 0 
     source_sequence_number         = 0 
$4 = void

# now try to catch when the file info object is set to NULL_FILE

(gdb) b Sg_File_Info::set_file_id(int)
Breakpoint 2 at 0x7ffff3550e05: file Cxx_Grammar.C, line 16410.

(gdb) cond 2 (unsigned long)this==(unsigned long)0x7fffe9b3fc90
(gdb) r


(gdb) b Sg_File_Info::post_construction_initialization()
Breakpoint 5 at 0x7ffff3550822: file Cxx_Grammar.C, line 16311.
(gdb) cond 5 (unsigned long)this==(unsigned long)0x7fffe9b3fc90
(gdb) r
Starting program: /home/liao6/workspace/rose/installed/bin/rose-compiler -c main.c
warning: File "/nfs/casc/overture/ROSE/opt/rhel8/x86_64/gcc/10.3.0/mpc/1.0.3/mpfr/3.1.4/gmp/6.1.0/lib64/libstdc++.so.6.0.28-gdb.py" auto-loading has been declined by your `auto-load safe-path' set to "$debugdir:$datadir/auto-load".
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib64/libthread_db.so.1".

Breakpoint 1, main (argc=3, argv=0x7fffffffa5e8) at ../../src/rose-compiler.C:9
9         ROSE_INITIALIZE;
(gdb) c
Continuing.

Breakpoint 5, Sg_File_Info::post_construction_initialization (this=0x7fffe9b3fc90) at Cxx_Grammar.C:16311
16311        preventConstructionOnStack(this);
(gdb) bt
#0  Sg_File_Info::post_construction_initialization (this=0x7fffe9b3fc90) at Cxx_Grammar.C:16311
#1  0x00007ffff3550580 in Sg_File_Info::Sg_File_Info (this=0x7fffe9b3fc90, filename=..., line=0, col=0) at Cxx_Grammar.C:16272
#2  0x00007ffff354eb76 in Sg_File_Info::generateDefaultFileInfo () at Cxx_Grammar.C:15837
#3  0x00007ffff4dd8f73 in SageInterface::setSourcePositionToDefault<SgLocatedNode> (node=0x7fffea0b5030) at ../../../../../src/frontend/SageIII/sageInterface/sageInterface.C:7161
#4  0x00007ffff4d7636e in SageInterface::setSourcePosition (node=0x7fffea0b5030) at ../../../../../src/frontend/SageIII/sageInterface/sageInterface.C:7562
#5  0x00007ffff4d75efe in SageInterface::setOneSourcePositionNull (node=0x7fffea0b5030) at ../../../../../src/frontend/SageIII/sageInterface/sageInterface.C:7338
#6  0x00007ffff4cc663c in SageBuilder::buildInitializedName_nfi (name=..., type=0x7fffe96d3010, init=0x0, declptr=0x0) at ../../../../../src/frontend/SageIII/sageInterface/sageBuilder.C:1275

... edgRose related call stack info ommitted here....

#17 0x00007ffff34695cb in SgSourceFile::build_C_and_Cxx_AST (this=0x7fffea439010, argv=..., inputCommandLine=...) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:4085
#18 0x00007ffff346a262 in SgSourceFile::buildAST (this=0x7fffea439010, argv=..., inputCommandLine=...) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:4366
#19 0x00007ffff3466db2 in SgFile::callFrontEnd (this=0x7fffea439010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:2121
#20 0x00007ffff3463ad2 in SgSourceFile::callFrontEnd (this=0x7fffea439010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:1588
#21 0x00007ffff346232c in SgFile::runFrontend (this=0x7fffea439010, nextErrorCode=@0x7fffffff969c: 0) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:1221
#22 0x00007ffff3468226 in Rose::Frontend::RunSerial (project=0x7fffea5a5010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:3410
#23 0x00007ffff3467f13 in Rose::Frontend::Run (project=0x7fffea5a5010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:3335
#24 0x00007ffff3463ec9 in SgProject::RunFrontend (this=0x7fffea5a5010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:1613
#25 0x00007ffff3464417 in SgProject::parse (this=0x7fffea5a5010) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:1670
#26 0x00007ffff34633b9 in SgProject::parse (this=0x7fffea5a5010, argv=...) at ../../../../src/frontend/SageIII/sage_support/sage_support.C:1524
#27 0x00007ffff5f6683d in frontend (argv=..., frontendConstantFolding=false) at ../../../src/roseSupport/utility_functions.C:769
#28 0x0000000000413298 in main (argc=3, argv=0x7fffffffa5e8) at ../../src/rose-compiler.C:37

```