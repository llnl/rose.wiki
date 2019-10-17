These are the commands for the **experimental** installation of ROSE pre-built binaries using apt-get on Ubuntu:18.04. The rose-development archive is periodically updated based on the currently released development version while rose-stable is updated upon release. These packages are configured to support c,c++, and binaries. The `rose` includes the core rose libraries that are installed by a `make install-core`. The `rose-tools` package will install the tools done by `make install-tools` in addition to the rose core libraries.
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:rosecompiler/rose-development # Replace rose-development with rose-stable for release version
sudo apt-get install rose
sudo apt-get install rose-tools # Optional: Installs ROSE tools in addition to ROSE Core
```
See [below](https://github.com/rose-compiler/rose/wiki/Install-Using-apt-get#using-behind-firewall) for additional instructions when installing behind some firewalls like at LLNL.
### What was installed
You can get a list of the installed tools by running the following command. 
```
dpkg -L rose rose-tools | grep /usr/bin/
```
### Testing
You can test the installation of ROSE using a ROSE based tool called backstroke. This tool will use rose-config to link to libraries and link to ROSE. Full testing instructions are below.
```
git clone https://github.com/LLNL/backstroke.git
cd backstroke
make
sudo make install
make check
```

# Troubleshooting
### Cannot add PPA
When attempting to add the repository the following error message can occur:
```
Cannot add PPA: 'ppa:~rosecompiler/ubuntu/rose-development'.
ERROR: '~rosecompiler' user or team does not exist.
``` 
When this happens you need to add the repository to the sources list directly. Add one of the following lines to `/etc/apt/sources.list`
```
#For development archive
deb http://ppa.launchpad.net/rosecompiler/rose-development/ubuntu bionic main
#For release archive
deb http://ppa.launchpad.net/rosecompiler/rose-stable/ubuntu bionic main
```
Then run `sudo apt-get update` and `sudo apt-get install rose`.

### Cannot Verify Signiture
When adding the repository if the following error can occur.
```
Err:3 http://ppa.launchpad.net/rosecompiler/rose-development/ubuntu bionic InRelease
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY DF61639161C9A719
Reading package lists... Done
W: GPG error: http://ppa.launchpad.net/rosecompiler/rose-development/ubuntu bionic InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY DF61639161C9A719
E: The repository 'http://ppa.launchpad.net/rosecompiler/rose-development/ubuntu bionic InRelease' is not signed.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```
To fix this you need to manually get the public key for the repository, run the following command.
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys DF61639161C9A719
```
Then run `sudo apt-get update` and `sudo apt-get install rose`.
# Using Behind Firewall
To use these instructions you will need open ssh ports. Start by running the following commands.
```
sudo apt-get install software-properties-common
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys DF61639161C9A719
```
Then one of the following lines to the file `/etc/apt/sources.list`.
```
#For development archive
deb http://ppa.launchpad.net/rosecompiler/rose-development/ubuntu bionic main
#For release archive
deb http://ppa.launchpad.net/rosecompiler/rose-stable/ubuntu bionic main
```
Then finish by running the following commands.
```
sudo apt-get update
sudo apt-get install rose
sudo apt-get install rose-tools # Optional: Installs ROSE tools in addition to ROSE Core
```

# For maintainers

The instructions and scripts about how to support apt-get for ROSE:

https://github.com/chunhualiao/rose-apt-get