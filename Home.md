Welcome to the mac-ops wiki!

Configuring someone's laptop for them is like buying them clothing or art. It's a nice thing to do _in theory_ but it rarely ever works out.

It may not make sense to use this - as is. Rather, perhaps to fork it and make it your own. For those shell script purists, this is only a sketch. Eventually it will all be trashed in favor of Ansible automation. These are the broad strokes of the script: 

Install Homebrew:
* Tap Homebrew binaries
 * brew tap homebrew/binary                                                           
 * brew tap caskroom/fonts                                                            
* Open the cask room

Configure base shell options:
* ~/.bash_profile"
* ~/.bashrc"
* and some helper functions and aliases as well.


Install the GNU coreutils, grep, ed, sed, awk, find, and others. Then set environment to favor the GNU programs. Does it really make sense to work with Linux all day and write scripts using non-GNU versions of these tools? 

Install some programming tools and languages:
* Vim - the power and the glory
* git
* Bash
* Python
* Ruby
* Go

Install some DevOps tools:
* Vagrant
* Packer
* Terraform
* Ansible
* The AWS CLI (only needs your user name)
* VirtualBox
* Docker, etc.

Then configure shell options for each.


Afterwards it installs some helper utilities that we just can't live without, like: 
* nmap
* ssh-copy-id
* wget
* sshfs, etc.

It pulls my custom Vim [configuration](https://github.com/todd-dsm/vimSimple). Is for me after all :-)

Configures the macOS
* Gets rid of some annoying features. 
* Sets others for convenience.
* Covers a little security - very little.


Then it saves all the app/program changes and begins restoring your data - providing you have a [proper backup](https://github.com/todd-dsm/rsync-backups).


Then it's basically ready to use. Get back to work :-)