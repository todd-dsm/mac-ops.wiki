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

I _**HIGHLY**_ recommend [Homebrew] for any macOS program installations. If you're using mac-ops this is already done for you.

`brew install python python3`

Despite what the onscreen instructions tell you - _this is all_ that needs to be done.


## Install the awscli package
If you've made it this far, and per the directions above, the Linux the install will require `sudo`. The macOS install will not. Your version info should look similar - but not the same. If you're using mac-ops this is already done for you.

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

There are no distro-supported packages on macOS, only App Store updates - which are shamefully behind. Using Homebrew, all Python packages are available via pip - the way the Python gods intended. If you're using mac-ops this is already done for you.

```bash
pip3 install --upgrade awscli

aws --version
aws-cli/1.11.51 Python/3.6.0 Darwin/16.4.0 botocore/1.5.14
```

# The awscli Configuration Info
From here-down, the steps should be the same regardless of OS. 

First, check the current configuration info; it's very likely blank. Type `aws configure list` and review the output:

```bash
aws configure list
      Name                    Value             Type    Location
      ----                    -----             ----    --------
   profile                <not set>             None    None
access_key                <not set>             None    None
secret_key                <not set>             None    None
    region                <not set>             None    None
```

Minimally, you should have this information:
* aws_access_key_id
* aws_secret_access_key
* region
* output `<type>`

If you're an AWS veteran then you should have this information. If not, you need to get it.

## Create an AWS IAM Account and a new User

1. Open a browser and navigate to the [AWS Signup] and create an account. 
2. Follow the instructions and swipe the card. There is no other way. Everything will be free for the first 12 months anyway. By then you'll be making enough money to afford this easily.
3. The credentials used to create the AWS account were assigned to a `root` level user. Do not use these credentials. Rather, create a less-privileged user.
4. Navigate to IAM: Services (menu; top-left) > Security, Identity > IAM. 
5. Select Groups from the left nav.
6. Create a new group; Group Name: 'sysadmins' - or something intuitively obvious.
7. Attach Policy: AdministratorAccess. It's broad but you're just starting out. This can be narrowed later.
8. Review: if everything looks good: Create Group. 
9. Select Users from the left nav.
10. Assign a 'User Name' to this account.
11. Add Users to Group: Provide a User Name and grant 'Programmatic access' and 'AWS Management Console access'. Since this account is for you, specify 'Custom password'. Uncheck 'Require password reset'.
12. Click the button 'Next: Permissions'. Check the box for the 'sysadmins' group.
13. Click the button 'Next: Review'. If everything looks good: Create User. 
14. On the Success page, copy the 'Access key ID' Secret access key' to a _temporary_ text file. You won't ever get this information again.
15. Leave this browser window up for a moment.
16. Open a new tab and navigate to the [AWS Console].
17. To the right of your name, note the region. For example, mine is Oregon.
18. Check the [region index] to see which region is yours. For example, mine default region is in Oregon and AWS understands that as 'us-west-2'.


## Configure The awscli

Back in the Terminal enter this command:
`aws configure --profile yourAWSUserName`

Substitute `yourAWSUserName` with whatever user name you assigned yourself in Step 10 above.

The setup will ask you some questions, provide the answers from steps above: (example info)

```bash
AWS Access Key ID [None]: AKIAIBZEB3BH3WAWIRAQ    # Get this from your open browser window
AWS Secret Access Key [None]: OXQP3fZjKJcfQzX/xtljcgmXDstK4HaVrCgP4ioD  # Also from the browser window
Default region name [None]: us-west-2
Default output format [None]: JSON
```

_NOTE: if you don't know which output format to use then default to JSON._


List the user configuration now:

```bash
aws configure list --profile yourAWSUserName
      Name                    Value             Type    Location
      ----                    -----             ----    --------
   profile          yourAWSUserName           manual    --profile
access_key     ****************IRAQ shared-credentials-file    
secret_key     ****************4ioD shared-credentials-file    
    region                us-west-2      config-file    /Users/yourUserName/.aws/config
```

This looks much better. NOTE: the value of 'config-file' is `/Users/yourUserName/.aws/config`. We'll come back to that.


## Export Variables to the Environment

Life can be hard or easy. If you want an easy life, set some variables in `~/.bashrc` so that programs like Packer and Terraform can use them. Here's how:

Edit your `~/.bashrc` file and add this content. If you're using mac-ops this is already in `~/.bashrc` but it's unconfigured.

```bash
###############################################################################
###                                 Amazon                                  ###
###############################################################################
complete -C "$(type -P aws_completer)" aws
#export AWS_REGION='yourAWSRegion'
#export AWS_PROFILE='yourAWSUserName'
export AWS_CONFIG_FILE="$HOME/.aws/config"
```

Substitute `yourAWSRegion` and `yourAWSUserName` for your own region and user name. Uncomment these lines Then save the file.

This is what's been done:

1. aws cli command completion is in place. You can tab-complete commands now.
2. A value has been provided for `AWS_REGION` to _your_ user environment; it's okay - it's not a state secret.
3. A value has been provided for `AWS_PROFILE` to _your_ user environment. It's more of a secrete but it's only available to _your_ environment. Nobody else can see this value, only you. 
6. The AWS cli has been directed to the standard location of it's configuration file.

To activate these changes:
`source ~/.bashrc`







[Fedora]:https://getfedora.org/en/workstation/
[Debian]:https://www.debian.org/devel/debian-desktop/
[Ubuntu]:https://www.ubuntu.com/desktop
[Homebrew]:https://brew.sh/
[AWS Signup]:https://console.aws.amazon.com/billing/home
[AWS Console]:https://console.aws.amazon.com/console/home
[region index]:http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-available-regions

