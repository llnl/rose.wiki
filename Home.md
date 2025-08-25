## About ROSE

Developed at [Lawrence Livermore National Laboratory](https://llnl.gov/) (LLNL), ROSE is an open source compiler infrastructure to build source-to-source program transformation and analysis tools for large-scale C (C89 and C98), C++ (C++98 and C++11), UPC, Fortran (77, 95, 2003), OpenMP, Java, Python, PHP, and Binary applications. ROSE users range from experienced compiler researchers to library and tool developers who may have minimal compiler experience. ROSE is particularly well suited for building custom tools for static analysis, program optimization, arbitrary program transformation, domain-specific optimizations, complex loop optimizations, performance analysis, and cyber-security.  

Software Release #: LLNL-CODE-155962

The primary goal of the ROSE project is to optimize applications within the U.S. Department of Energy (DOE).

ROSE aims to be:
* A library (and set of associated tools) to quickly and easily apply compiler techniques to one's code in order to improve application performance and developer productivity.
* A research and development compiler infrastructure for for writing custom source-to-source translators to perform source code transformations, analysis, and optimizations.

## Documentation

Links
 * ROSE Doxgen API
     * Main site: http://rosecompiler.org/ROSE_HTML_Reference/index.html
     * Backup site: https://rose-compiler.github.io/
 * [FAQ](https://github.com/rose-compiler/rose/wiki/FAQ)
 * The ROSE [Wikibook](https://en.wikibooks.org/wiki/ROSE_Compiler_Framework) is the community editable documentation.
 * DeepWiki Generated Docs, Diagrams https://deepwiki.com/rose-compiler/rose
     * You can also ask questions regarding the codebase
     * https://deepwiki.com/rose-compiler/rose-full  This version includes generated source files
Some docs are no longer maintained and may be out of date, but still contain useful information.
  * Developer's Guide ([pdf](http://rosecompiler.org/uploads/ROSE_DeveloperInstructions.pdf))
  * User Manaual ([pdf](http://rosecompiler.org/uploads/ROSE-UserManual.pdf))
  * General Tutorials ([pdf](http://rosecompiler.org/uploads/ROSE-Tutorial.pdf))
  * [Publications](https://github.com/rose-compiler/rose/wiki/Publications)
  * [Recent News](https://github.com/rose-compiler/rose/wiki/Recent-News)

As a backup, they are also saved at https://github.com/rose-compiler/docs . 

## Approach

* Cutting-edge research on source- and high-level compiler analysis and optimization algorithms.
* Best-practice software development to incorporate existing compiler techniques to and develop new ones.
* Pre-built ROSE tools to perform program transformation, analysis and optimization of source code.
* An easy-to-use API to build customized, domain-specific compiler-based analysis, transformation, and optimization tools.

## [How to Set Up ROSE](https://github.com/rose-compiler/rose/wiki/How-to-Set-Up-ROSE)
   * Binary Installation:
      * [Ubuntu 18.04 and 20.04: ROSE Binary Installation Using apt-get](https://github.com/rose-compiler/rose/wiki/Install-Using-apt-get)
      * [CentOS/Red Hat 7 and 8: ROSE Binary Installation Using yum](https://github.com/rose-compiler/rose/wiki/Install-Using-yum)
   * Build From Source: 
      * General ROSE installation instructions: [Install Rose From Source](https://github.com/rose-compiler/rose/wiki/Install-Rose-From-Source).
     * System specific instructions:
       * [Ubuntu 18.04/20.04](https://github.com/rose-compiler/rose/wiki/Installation-on-Ubuntu-From-Source) 
       * [Redhat/Centos 7](https://github.com/rose-compiler/rose/wiki/Installation-on-CentOS-From-Source) 
       * [Redhat/Centos 8](https://github.com/rose-compiler/rose/wiki/Installation-on-CentOS-8-From-Source)
     * [Source Install Using Spack](https://github.com/rose-compiler/rose/wiki/Source-Install-Using-Spack)
     * Windows 10 supports Ubuntu through [the Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about). You can install Ubuntu as a Windows App and then [install ROSE inside Ubuntu](https://github.com/rose-compiler/rose/wiki/Installation-on-Ubuntu-From-Source).
     * [Install ROSE with Clang as frontend](https://github.com/rose-compiler/rose/wiki/Install-ROSE-with-Clang-as-frontend)
## How to Get Started Using ROSE
 * [For Users of ROSE-based Tools](https://github.com/rose-compiler/rose/wiki/Using-ROSE-Based-Tools)
 * [For Developers of ROSE-based Tools](https://github.com/rose-compiler/rose/wiki/Developing-ROSE-based-Tools)
 * [For Developers of ROSE Core libraries](https://github.com/rose-compiler/rose/wiki/Developing-ROSE-Core-Libraries)

## Contributors

Project Lead: Dan Quinlan

Staff (listed in alphabetical order by last name):  
* Jim Leek
* Chunhua Liao 
* Pei-Hung Lin 
* Robb Matzke 
* Matt Sottile 
* Tristan Vanderbruggen 
* Qing Yi

Post-doc: 