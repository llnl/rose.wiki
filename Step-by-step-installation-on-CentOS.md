TODO: PAGE IS A WORK IN PROGRESS

In this tutorial, we show how to build ROSE Compiler on CentOS 7.6. This tutorial is part of ROSE's release process where it is tested using Docker (`docker run -ti centos:7.6.1810`). This tutorial is restricted to installing ROSE for C/C++ and binaries.

This tutorial assumes that you are using the default compiler for CentOS 7 which is GCC 4.8.5 (the boost version is also old).
However, ROSE considers this compiler to be a `legacy` compiler and testing is limited to the very core of ROSE.
In general, we advise to use GCC 6 or later. This guide will give information specific to CentOS bu for more in depth and general information see [Installing the compiler and boost from source](https://github.com/rose-compiler/rose/wiki/Installing-the-compiler-and-boost-from-source).

## From source code

In this section, we explain each step in detail, if you are impatient, skip to the end to get all the commands in a single code section.
The resulting directory will look like:
```
/path/for/ROSE/
  |- src/
  |    |- ... # ROSE source tree
  |- build/
  |    |- ... # ROSE build tree
  |- install/
  |    |- bin/
  |    |   |- rose-config
  |    |   |- rose-compiler
  |    |   |- rose-cc
  |    |   |- rose-c++
  |    |- lib/
  |    |   |- ... # installed libraries
```


### Initial Setup

We assume your system has the basic dependencies for rose as well as a compatible compiler, if not they can be set up with the following commands.

```
yum update -y --skip-broken
yum install -y \
        tar git wget nss curl libcurl cpio man bzip2 bzip2-devel\
        python python-pip python-devel \
        make cmake automake libtool \
        libtool-ltdl-devel \
        libquadmath-devel \
        which patch java-1.8.0-openjdk \
        flex bison ghostscript byacc \
        centos-release-scl 
``` 
Then to switch to a compatible compiler run the following commands to begin using a dev tool set with gcc 7.3.

```
yum install -y devtoolset-7
scl enable devtoolset-7 bash
```
### Build Boost step
With the updated version of gcc you need to compiler a newer version of Boost. The first step is to download and extract an appropriate version of Boost.
```
export PREFIX=/path/for/ROSE/
wget --no-check-certificate -nv https://sourceforge.net/projects/boost/files/boost/1.62.0/boost_1_62_0.tar.bz2/download -O boost_1_62_0.tar.bz2
tar jxf boost_1_62_0.tar.bz2
rm boost_1_62_0.tar.bz2
cd boost_1_62_0
```
Once you have extracted Boost run the following commands to install to the local directory.
```
./bootstrap.sh --prefix="./install" --with-libraries=all
./b2 --prefix="./install" -std=c++11 install
```
Then set up appropriate environment variables for ROSE to find Boost.
```
export LD_LIBRARY_PATH="${PREFIX}/boost_1_62_0/install/lib:${LD_LIBRARY_PATH}"
export BOOST_ROOT="${PREFIX}/boost_1_62_0/install"
```
### ROSE's source-code

ROSE's source-code is distributed on [GitHub](https://github.com/rose-compiler/rose).
We advice people to clone the release branch with: 
```
cd ${PREFIX}
git clone -b release https://github.com/rose-compiler/rose.git src
```
Any version of ROSE (include latest development) can be obtained through tagged git commits and the develop branch.

### Build ROSE step

This step translate Makefiles written for automake and generate the configuration script.
```
cd "${PREFIX}/src"
./build
```

### Configure step

In this step, we use autoconf to generate the Makefile for the specific configuration of ROSE that we want to install. The argument to the configure script are the following:
 * specify the installation directory with: `--prefix=${PREFIX}/install`
 * enable only C/C++ and binaries support with: `--enable-languages=c,c++,binaries`
 * To get the most recent version of the C/C++ frontend use: `--enable-edg_version=5.0` (this should become the default soon)
```
mkdir "${PREFIX}/build"
cd "${PREFIX}/build"
../src/configure --prefix="${PREFIX}/install" \
                  --enable-languages=c,c++,binaries \
                  --enable-edg_version=5.0 \
                  --with-boost="${BOOST_ROOT}"
```

### Compile step

Finally, ROSE is compiled by running `make`. You should select an appropriate level of parallelism. A safe rule-of-thumb is one for each 1.4GB of RAM because a few files require that much memory to compile.
```
cd "${PREFIX}/build"
make core -j10 # Assume 16GB of RAM
make install-core -j10 # Assume 16GB of RAM
make check-core -j10 # Assume 16GB of RAM
```
The commands above install and check ROSE's core. If you want to install some of ROSE supported tools, you can run:
```
cd "${PREFIX}/build"
make install-tools -j10
```

### Summary

The following code section shows all the command required to install ROSE.
You simply need to define the environment variable **ROSE_HOME**.
If you are not running as root in a docker image do not forget to add `sudo` to the first two lines.
Finally, you only need the last line if you interested into one of the ROSE's tool maintained internally.
```
apt-get update -y
# TODO apt-get install -y git wget make automake libtool gcc g++ libboost-all-dev flex bison ghostscript
mkdir -p $ROSE_HOME
git clone -b release https://github.com/rose-compiler/rose.git $ROSE_HOME/src
cd $ROSE_HOME/src
./build
mkdir $ROSE_HOME/build
cd $ROSE_HOME/build
$ROSE_HOME/src/configure --prefix=$ROSE_HOME/install \
                  --enable-languages=c,c++,binaries \
                  --enable-edg_version=5.0
make install-core -j10 # Assume 16GB of RAM
make check-core
make install-tools -j10
```

## With YUM

We are **not** planning to build packages for CentOS/RedHat.

## ROSE's binary installer

Another way to install ROSE is to use a binary installer, this installer is meant for users without `sudo` privileges. As soon as this process is finalized we will describe it here.
