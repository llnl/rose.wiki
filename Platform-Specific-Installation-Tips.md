Welcome to the rose wiki!

# Platform specific installation tips

## RedHat 7

Problem when running ./build


    checking for glibtool...
    + /usr/bin/libtoolize --force --copy --ltdl --automake
    libtoolize: `COPYING.LIB' not found in `/usr/share/libtool/libltdl'
    libtool error: you may need to install libtool development package

Solution: 

    sudo yum install libtool-ltdl-devel


Typical configuration we use
* Boost 1.60.0
* GCC 4.9.3

# How to decide the number of processes to build ROSE

```
NUM_PROCESSORS="$(lscpu | grep "^CPU(s):" | grep -o -E '[0-9]+')"
THREADS_PER_CORE="$(lscpu | grep "^Thread(s) per core:" | grep -o -E '[0-9]+')"
CORE_NUMBERS=$(expr $NUM_PROCESSORS / $THREADS_PER_CORE)
make -j${CORE_NUMBERS} 

```