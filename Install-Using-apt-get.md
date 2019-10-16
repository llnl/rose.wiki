These are the commands for the **experimental** installation of ROSE pre-built binaries using apt-get on Ubuntu:18.04. This version is periodically updated based on the currently released development version and is configured for c and c++. The `rose` includes the core rose libraries that are installed by a `make install-core`. The `rose-tools` package will install the tools done by `make install-tools` in addition to the rose core libraries.
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:rosecompiler/rose-development
sudo apt-get install rose
sudo apt-get install rose-tools # Optional: Installs ROSE tools in addition to ROSE Core
```
See [below](https://github.com/rose-compiler/rose/wiki/Install-Using-apt-get#using-behind-firewall) for additional instructions when installing behind some firewalls like at LLNL.

# Troubleshooting
### Cannot add PPA
When attempting to add the repository the following error message can occur:
```
Cannot add PPA: 'ppa:~rosecompiler/ubuntu/rose'.
ERROR: '~rosecompiler' user or team does not exist.
``` 
When this happens you need to add the repository to the sources list directly. Add the following line to `/etc/apt/sources.list`
```
deb http://ppa.launchpad.net/rosecompiler/rose/ubuntu bionic main 
```
Then run `apt-get update` and `apt-get install rose`.

### Cannot Verify Signiture
When adding the repository if the following error can occur.
```
Err:3 http://ppa.launchpad.net/rosecompiler/rose/ubuntu bionic InRelease
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY DF61639161C9A719
Reading package lists... Done
W: GPG error: http://ppa.launchpad.net/rosecompiler/rose/ubuntu bionic InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY DF61639161C9A719
E: The repository 'http://ppa.launchpad.net/rosecompiler/rose/ubuntu bionic InRelease' is not signed.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```
To fix this you need to manually get the public key for the repository, run the following command.
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys DF61639161C9A719
```
Then run `apt-get update` and `apt-get install rose`.
# Using Behind Firewall
To use these instructions you will need open ssh ports. Start by running the following commands.
```
apt-get install software-properties-common
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys DF61639161C9A719
```
Then add the following lines to the file `/etc/apt/sources.list`.
```
deb http://ppa.launchpad.net/rosecompiler/rose/ubuntu bionic main
```
Then finish by running the following commands.
```
apt-get update
apt-get install rose
apt-get install rose-tools # Optional: Installs ROSE tools in addition to ROSE Core
```

# For maintainers

The instructions and scripts about how to support apt get for ROSE:

https://github.com/chunhualiao/rose-apt-get