These are the commands for the experimental installation of ROSE pre-built binaries using apt-get on Ubuntu:18.04.
```
apt-get install software-properties-common
add-apt-repository ppa:rosecompiler/rose
apt-get install rose
```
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
then run `apt-get update`.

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