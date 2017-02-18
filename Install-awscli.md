# Install the Universal Command Line Environment for AWS
These are instructions to walk through the setup of an Amazon IAM account on a local workstation so commands can be issued to the AWS API from a terminal.

***

## Prerequisites
Python is the only package required to install the awscli.


## Install Python
Any of these methods assume that you should **_- first -_** have a fully updated OS.

The install steps also assume that you should be able to upgrade python without considerations. Maybe you have written a program that depends on python3.3? Upgrade carefully.

Past that, whether python2 or python3 is only different based on your needs. The awscli will install from either version. If it helps, I have both versions installed side-by-side with Vim compiled for python3 support; the python2 install only exists for Ansible. Then, all new development is done in python3 and Ansible will still run happily. But these are _my_ distinctions.

**Linux**:

A quick note about python versions and various distros. The python language versions and pip package installations are the least-standardized and messiest management of any important package available for install. That said, there are a few rules:

1. Only use the packages provided by the distro to install additional python packages. 
2. When you cannot find a python package the distro offers, then use `pip`/`pip3`. 

We still have to get our work done, right?

[Fedora] Workstation

Both `python` and `python3` are installed by default. To upgrade them:

```bash
sudo dnf upgrade -y python*
...

python3 --version
Python 3.5.2
```

[Debian] - and derivatives, like [Ubuntu]

Only `python2.7` is installed by default. To upgrade:

`sudo apt-get upgrade`

To display the system-supported version info: 
```bash
apt-cache policy python3 python
python3:
  Installed: 3.4.2-2
  Candidate: 3.4.2-2
  Version table:
 *** 3.4.2-2 0
        500 http://httpredir.debian.org/debian/ jessie/main amd64 Packages
        100 /var/lib/dpkg/status
python:
  Installed: 2.7.9-1
  Candidate: 2.7.9-1
  Version table:
 *** 2.7.9-1 0
        500 http://httpredir.debian.org/debian/ jessie/main amd64 Packages
        100 /var/lib/dpkg/status
```

_NOTE: getting the latest version of python for any platform requires a bit of research on your part._ I'll update these instructions later.

**macOS**: (Homebrewed Python/Python3)

I _**HIGHLY**_ recommend [Homebrew] for any macOS program installations. 

`brew install python python3`

Despite what the onscreen instructions tell you - _this is all_ that needs to be done.


## Install the awscli package
If you've made it this far, and per the directions above, the Linux the install will require `sudo`. The macOS install will not. Your version info should look similar - but not the same.

**Linux**:

Fedora Workstation

Install the distro-supported package:

```bash
sudo dnf install -y awscli
...

aws --version
aws-cli/1.11.40 Python/3.5.2 Linux/4.8.6-300.fc25.x86_64 botocore/1.5.3
```

[Debian] - and derivatives, like [Ubuntu]

```bash
sudo apt-get install -y awscli
...

aws --version
aws-cli/1.4.2 Python/3.4.2 Linux/3.16.0-4-amd64
```

**macOS**:

There are no distro-supported packages on macOS, only App Store updates - which are shamefully behind. Using Homebrew, all Python packages are available via pip - the way the Python gods intended:

```bash
pip3 install --upgrade awscli

aws --version
aws-cli/1.11.51 Python/3.6.0 Darwin/16.4.0 botocore/1.5.14
```







[Fedora]:https://getfedora.org/en/workstation/
[Debian]:https://www.debian.org/devel/debian-desktop/
[Ubuntu]:https://www.ubuntu.com/desktop
[Homebrew]:https://brew.sh/