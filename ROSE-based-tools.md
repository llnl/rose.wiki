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
| bat-lsb | Megachiropteran|  |
| | |  |
| | |  |
| | |  |
| | |  |