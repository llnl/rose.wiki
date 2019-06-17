# ROSE-Based Tools

A list of tools based on ROSE.

## Source transformation tools

identityTranslator Simplest source-to-source translator built using ROSE.

dotGenerator and dotGeneratorWholeASTGraph Generate dot graph dump of AST

pdfGenerator Generate pdf dump of AST

autoPar Automatic Parallelization using OpenMP

Declaration Move Tool Re-scoping variable declarations

## Binary analysis tools

Binary analysis tools all show a Unix-style man page when invoked with "--help". This list gives the location of the tool and a brief description of what it does. The locations are:

* ROSE: You can find the source code for the tool in the ROSE repository, usually under the "projects" directory, and most often in "projects/BinaryAnalysisTools".
* Megachiropteran: these tools are available to collaborators and are mostly useful for debugging. BTW, megachiropteran means "big BAT" and "BAT" stands for "binary analysis tool". It also has the distinction of being one half of the most complex common anagram pair in the English language (I'll leave it to you to find the other word, which is much more common than megachiropteran).

| __Name__ | __Location__ | __Purpose__ |
|-------------|------------|------------|
| astDiffBinary | ROSE | Computes various edit distance metrics to measure the distance between two binary functions. |
| bat-ana | Megachiropteran | This tool runs the initial steps needed by almost all other analysis tools: parsing ELF and PE containers, initializing simulated virtual memory; deciding which addresses are instructions and decoding them; partitioning decoded addresses into basic blocks and functions; generating the global control flow graph (CFG) and address usage map (AUM); optionally running post-partitioning analyses such as may-return, stack-delta, calling-convention, etc. The results are saved in a binary analysis state file (*.rba) that can be read by other tools. |
| bat-cc | Megachiropteran | This tool runs the ROSE calling-convention analysis and either reports the results or inserts them into the binary analysis state file. |
| bat-cfg | Megachiropteran | Prints various kinds of control flow graphs, such as the global CFG, function CFGs, or region CFGs. It can show the CFG in human readable format or as GraphViz output and has numerous switches for controlling the style. |
| bat-cg | Megachiropteran | Prints information about the function call graph. It can show human-readable information about individual functions (the function's callers and callees), or it can produce GraphViz output of the entire call graph. |
| bat-dis | Megachiropteran | Disassembly lister. This tool reads a binary analysis state file and produces assembly listings. It has numerous switches to control the format of the output. Note that ROSE listings are intended for human consumption and it generally doesn't work to feed them into an assembler to produce a new binary. |
| bat-lsb | Megachiropteran | Reads a binary analysis state file and lists information about each basic block, such as the number of instructions and the virtual address segments. Note that ROSE's definition of basic block is different than some other tools in that ROSE does not require the instructions to be adjacent to each other in memory; a basic block can have internal unconditional branches as long as no interior instruction is a successor of some other basic block. The output is intended to be in a format that's easily used by other tools. |
| bat-lsf | Megachiropteran | Reads a binary analysis state file and lists information about each function. The output is intended to be in a format that's easily used by other tools. |
| bat-mem | Megachiropteran | Reads a binary analysis state file and shows information about the simulated virtual memory. |
| bat-stack-deltas | Megachiropteran | Reads a binary analysis state file, runs the stack delta analysis for functions where it hasn't already been run (in parallel), and reports the results in a format that's easy for other tools to read. The output consists of memory address intervals for instruction sequences and how their incoming and outgoing stack pointers relate to the initial stack pointer at the start of the function. This is useful for unwinding call frames when there's no frame pointer register. |
| BinaryCloneDetection | ROSE | This is a suite of tools to incrementally build a database and query it for results in order to find similar functions across executables based on their symbolic behavior. |
| binaryToSource | ROSE | Generates a low-level C source code for any architecture for which ROSE has instruction semantics. |
| bROwSE-server | ROSE | This was our first foray into embedding the ROSE library in a web server. The server analyzes the binary and the user connects to it with a web browser to see results. The server supports analyzing any binary format and architecture supported by ROSE, interactive adjustments to the virtual memory map, disassembling and partitioning, program indexed by functions showing various function properties that can be sorted, graph-based disassembly listings using the CFG, traditional linear assembly listings, cross references for constants, decoded strings, hexdumps of virtual memory, symbolic data-flow results, lists of magic numbers, etc. |
| checkExecutionAddresses | ROSE | Compares a dynamically-generated execution trace of a Linux program with the statically-generated global control flow graph and reports differences. |
| debugSemantics | ROSE | Instruction semantics trace tool. This tool runs instruction semantics in various domains and reports all operations and states per basic block. It's main purpose is to have an easy and extensible way for users to check whether semantics are operating as they expect, and to be able to report bugs that the ROSE developers can reproduce. |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |
| | ROSE |  |