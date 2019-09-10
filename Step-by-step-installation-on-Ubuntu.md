In this tutorial, we show how to build ROSE Compiler on Ubuntu 18.04 (current LTS ; we also test 16.04). This tutorial is part of ROSE's release process where it is tested using Docker (`docker run -ti ubuntu:18.04`). This tutorial is restricted to installing ROSE for C/C++ and binaries.

## From source code
The following code section shows all the command required to install ROSE, we will go into more detail in the following sections. If you are not running as root in a docker image do not forget to add `sudo` to the first two lines. Finally, you only need the last line if you interested into one of the ROSE's tool maintained internally.
```
export ROSE_HOME=/path/to/ROSE/HOME
apt-get update -y
apt-get install -y git wget make automake libtool gcc g++ libboost-all-dev flex bison ghostscript
mkdir -p ${ROSE_HOME}
git clone -b release https://github.com/rose-compiler/rose.git ${ROSE_HOME}/src
cd ${ROSE_HOME}/src
./build
mkdir ${ROSE_HOME}/build
cd $ROSE_HOME/build
${ROSE_HOME}/src/configure --prefix=${ROSE_HOME}/install \
                  --enable-languages=c,c++,binaries \
                  --with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu 
make core -j10 # Assume 16GB of RAM
make install-core -j10 
make check-core -j10
make install-tools -j10 #Only if you want to install tools
```

### Initial Setup
First step is to set the location for the ROSE install. Under this directory the source, build, and install trees will be placed.
```
export ROSE_HOME=/path/to/ROSE/HOME
```
To install ROSE, you will need the following packages:
 * `git` to obtain the source code
 * `wget` to download the EDG binary
 * `automake`, `make` and `libtool` to configure and build
 * `gcc` and `g++` to compile
 * `libboost-all-dev` is used by ROSE (esp. filesystem)
 * `flex`, `bison` and `ghostscript` are currently necessary dependencies
Full dependency information can be found [here](https://github.com/rose-compiler/rose/wiki/Software-Dependencies)

```
apt-get update -y
apt-get install -y git wget make automake libtool gcc g++ libboost-all-dev flex bison ghostscript
```

### ROSE's source-code

ROSE's source-code is distributed on [GitHub](https://github.com/rose-compiler/rose). It is highly recomended to clone the release banch, more information about versions of ROSE can be found [here](https://github.com/rose-compiler/rose/wiki/Distribution).

```
mkdir -p ${ROSE_HOME}
git clone -b release https://github.com/rose-compiler/rose.git ${ROSE_HOME}/src
```
### Build step

This step translate Makefiles written for automake and generate the configuration script.
```
cd ${ROSE_HOME}/src
./build
```

### Configure step

In this step, we use autoconf to generate the Makefile for the specific configuration of ROSE that we want to install. The argument to the configure script are the following:
 * specify the installation directory with: `--prefix=${ROSE_HOME}/install`
 * enable only C/C++ and binaries support with: `--enable-languages=c,c++,binaries`
 * Ubuntu's distribution of Boost installs the libraries in a non-standard directory: `--with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu`
More information about configure options can be found [here](https://github.com/rose-compiler/rose/wiki/Configuring-ROSE)
```
mkdir ${ROSE_HOME}/build
cd ${ROSE_HOME}/build
${ROSE_HOME}/src/configure --prefix=${ROSE_HOME}/install \
                  --enable-languages=c,c++,binaries \
                  --with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu 
```

### Compile step

Finally, ROSE is compiled by running `make`. You should select an appropriate level of parallelism. A safe rule-of-thumb is one for each 1.4GB of RAM.
```
cd ${ROSE_HOME}/build
make core -j10 # Assume 16GB of RAM
make install-core -j10 
make check-core -j10
```
The commands above install and check ROSE's core. If you want to install some of ROSE supported tools, you can run:
```
cd ${ROSE_HOME}/build
make install-tools -j10 
```
