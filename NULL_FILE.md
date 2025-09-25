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
```