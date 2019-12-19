This page is about how to install ROSE from source using Spack which is a package management tool that is designed to support building multiple versions and configurations from source. Go to the [Spack](https://spack.readthedocs.io/en/latest/) documentation for more information about Spack.

Once Spack is set up you can run a simple Spack install for rose.
```
spack install rose
```
You can also specify the specific release version or develop branch you want.
```
spack install rose@0.9.13.0
spack install rose@develop
```
You can then use Spack to load ROSE into your environment.
```
spack load rose
``` 

For more information on the ROSE variants and versions available you can run the following.
```
spack info rose
```

