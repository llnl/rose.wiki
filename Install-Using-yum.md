WORK IN PROGRESS ---- SUBJECT TO CHANGE

Follow the steps below for the **experimental** installation of ROSE pre-built binaries packages using yum on CentOS/Red Hat 7. The development repo is periodically updated based on the current development version while the stable repo is updated upon release. These packages are configured to support c,c++, and binaries. The `rose` package includes the core rose libraries that are installed by a `make install-core`. 

* Installation Steps
Create the file `/etc/yum.repos.d/rose.repo` and add the following lines to the file in order to add the rose repo to the list of repos that yum will check. If you want the stable repo replace `development` in the first and third line with `stable`
```
[rose-development]
name = rose-rpm-repo
baseurl = http://rosecompiler.org/uploads/repos/rhel/7/development
gpgcheck = 0
enabled = 1

[rose-dependencies]
name = rose-dependencies-rpm-repo
baseurl = http://rosecompiler.org/uploads/repos/rhel/7/dependencies
gpgcheck = 0
enabled = 1
```
Once you add the repo you need to use yum update then you can yum install rose.
```
sudo yum update
sudo yum install rose
```