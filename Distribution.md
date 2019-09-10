ROSE is distributed under a [**modified BSD license**](https://raw.githubusercontent.com/rose-compiler/rose/release/COPYRIGHT).

# Source code on GitHub

The ROSE team at Lawrence Livermore National Laboratory makes both the development and release branches available through GitHub.
ROSE can be downloaded with standard Git commands. _Do not use Github's "Download ZIP" button since this strips necessary version information from the ZIP archive_.

## Release Branch (recommended)

Once every few months the development branch goes through extensive testing process. If successful a release is pushed to the ["release" branch](https://github.com/rose-compiler/rose) on GitHub.

```
git clone -b release https://github.com/rose-compiler/rose
```

## Development Branch

This [branch](https://github.com/rose-compiler/rose/tree/develop) undergoes a limited amount of testing and is intended for those users that require the latest bleeding edge versions and aren't afraid to get their hands dirty in source code. The "limited" testing includes running more than 50,000 tests on numerous operating systems and backend compilers for approximately three hours.

```
git clone -b develop https://github.com/rose-compiler/rose
```

## Tagged Version

Each time a version of the development branch is released it receives a tag. This version can be cloned if you want a specific version to the development branch.


```
git clone -b v0.9.11.107 develop https://github.com/rose-compiler/rose
```