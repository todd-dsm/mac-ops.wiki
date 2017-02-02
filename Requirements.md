# Requirements

## The Setup
* Backup some files before we begin (if `theEnv='TEST'`; we'll use these files for comparisons incase of failure)
* Restore the contents of `~/.ssh/` (required for Github clones)
* If we don't have it, add the Github remote RSA key to the local `~/.ssh/knownhosts` file 
* Restore `~/Documents/system` from backups (migrated settings for Terminal, IRC client, et al.)
 * If `theEnv='TEST'` this step requires data seeding
 * If `theEnv='LIVE'` configurations from the current system have to be stored in `~/Documents/system` and backed up.
* Configure the Shell: base options
* Start a tailored ~/.[bash_profile] and `~/.bashrc`

## System Installs
* [Homebrew]
 * [Taps]: binary
* Use a nice programming font: [Hack]

## Install [GNU Programs]
* [gnu-sed]
* [coreutils]
* Set new paths so we can use these programs to build the remainder.
* Set new man paths while we're at it.
 * System:   /usr/share/man
 * Homebrew: /usr/local/share/man

## Install more GNU Tools and
Since we work in Linux all day, does it really make sense to use UNIX versions of these tools? No.
* homebrew/dupes/[ed] --with-default-names                                 
* homebrew/dupes/[gzip]
* [gnu-indent] --with-default-names                                        
* [findutils] --with-default-names                                         
* [gnu-which] --with-default-names                                         
* [wget] --with-pcre                                                       
* [gnu-tar] --with-default-names                                           
* homebrew/dupes/[diffutils]
* [gnu-time] --with-default-names                                          
* homebrew/dupes/[grep] --with-default-names                               
* [gawk]
* [gnupg2]


Afterwards configure `~/.bashrc` with helper functions to use grep and find for common tasks.


## Useful System Utilities
* [git]
* [nmap]
* homebrew/dupes/[rsync]                                                   
* [ssh-copy-id]
* [watch]
* [tree]
* [pstree]
* [psgrep]
* [sipcalc]: [sipcalc-examples]
* [whatmask]
* [ipcalc]
* [dos2unix]
* [testdisk] TestDisk & PhotoRec help to recover volumes and files, even after `rm -rf filename`
* [tcl-tk] langauge; because you never know...


## Install the Casks (GUI Apps)
* [java] JRE latest/v1.8.0_121 - for Adobe CS support
* [VirtualBox]
* [wireshark]
* [flux]
* [osxfuse] and [sshfs]
* [atom]
* [gfxcardstatus] for those of us with docking stations
* [android-file-transfer]
* [Google Chrome]
* [VMware Fusion 7]

## Install and Configure common Programming Languages and Tools
* [Python] and Python3
 * [pip]
* [Ruby]
 * Update/Install [Gems]
* [Go]
* [Bash] - the real version
* [Vim]: The Power and the Glory
* [Neovim]: Modernized, turbo-charged Vim


## Install and Configure common DevOps Tools
* Amazon [AWS CLI]
* [Vagrant]
* [Packer]
* [Terraform]
* [Ansible]
* [Docker]
* Add a space for common remote access tokens
 * HashiCorp [Atlas] (`ATLAS_TOKEN`)                                                           
 * [Homebrew / Github] (`HOMEBREW_GITHUB_API_TOKEN`)
 * etc.


## Configure Vim
* Pull the code for [vimSimple]
 * Disable [python rope]
 * Add [JSON] filetype handling rules to Vim config

## Configure The macOS
* System-wide
 * Set the hostname(s)
  * hostname
  * Terminal hostname
  * AirDrop hostname
 * Save to the local disk by default - not iCloud.
 * Disable smart quotes and dashes system-wide
* The Finder
 * Display all folders in List View
 * Enable sidebar directories
 * New window displays home
 * Show status bar in Finder
 * Search the current folder by default
 * Display all file extensions in Finder
 * Screenshot behavior
  * Save all screenshots to ~/Pictures/screens
  * Create a softlink on the Desktop
  * Set screenshots without window shadows
 * Show battery percentage
 * Display Configuration
  * Don't show mirroring options in the menu bar
 * Display Date/Time formatted: 'EEE MMM d  h:mm a'
 * Do NOT create .DS_Store files on network volumes
 * Dialog Box behavior
  * Expand Save dialog box by default
  * Expand Print dialog box by default
* The Dock
 * Optional timing adjustments are included by not imposed on the system.
* Configure Basic OS Security
 * Disable Guest User at the Login Screen
 * Apple File Protocol
* Configure Application Behavior
 * TextEdit
* Stop Photos from opening automatically when plugging in iPhone [TEST]


## Restore Personal Data
Given there are [structured backups], the data restore process can be automated as well. These are the directories that will get restored:
* Desktop
* Documents
* Movies
* Music
* Pictures
* `~/vms` (where virtual machines are stored)
* `~/code` (where coding projects are stored)

The data restoration process is a single line in `bootstrap.sh`. In case the backups do not fit a common rsync structure, it can easily be commented out.


## Announcements
Print messages at the end of the script to indicate any last-minute configurations or validations that should be tended to post-configuration. A configuration duration is displayed at the end for my curiosity.


Fin~

[gnu-sed]:https://www.gnu.org/software/sed/
[coreutils]:https://www.gnu.org/software/coreutils/coreutils.html
[ed]:https://www.gnu.org/software/ed/
[gzip]:https://www.gnu.org/software/gzip/
[gnu-indent]:https://www.gnu.org/software/indent/
[findutils]:https://www.gnu.org/software/findutils/
[gnu-which]:https://savannah.gnu.org/projects/which/
[wget]:https://www.gnu.org/software/wget/
[gnu-tar]:https://www.gnu.org/software/tar/
[diffutils]:https://www.gnu.org/software/diffutils/
[gnu-time]:https://www.gnu.org/software/time/
[grep]:https://www.gnu.org/software/grep/
[gawk]:https://www.gnu.org/software/gawk/
[gnupg2]:https://www.gnupg.org/
[bash_profile]:https://www.gnu.org/software/bash/manual/bashref.html#Bash-Startup-Files
[Homebrew]:http://brew.sh/
[Taps]:https://github.com/Homebrew/brew/blob/master/docs/brew-tap.md
[Hack]:http://sourcefoundry.org/hack/
[GNU Programs]:https://www.gnu.org/software/software.en.html
[git]:https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
[nmap]:https://nmap.org/
[ssh-copy-id]:https://www.freebsd.org/cgi/man.cgi?query=ssh-copy-id
[watch]:https://sourceforge.net/projects/procps-ng/
[sipcalc]:http://www.routemeister.net/projects/sipcalc/description.html
[sipcalc-examples]:https://pablumfication.co.uk/2010/03/11/sipcalc/
[whatmask]:http://www.laffeycomputer.com/whatmask.html
[ipcalc]:http://jodies.de/ipcalc
[pstree]:http://www.thp.uni-duisburg.de/pstree/README
[psgrep]:https://github.com/jvz/psgrep
[rsync]:https://rsync.samba.org/
[tree]:http://mama.indstate.edu/users/ice/tree/
[dos2unix]:https://waterlan.home.xs4all.nl/dos2unix.html
[testdisk]:https://www.cgsecurity.org/wiki/PhotoRec
[java]:http://www.oracle.com/technetwork/java/javase/8u121-relnotes-3315208.html
[VirtualBox]:https://www.virtualbox.org/
[wireshark]:https://www.wireshark.org/
[tcl-tk]:http://www.tcl.tk/
[flux]:https://justgetflux.com/
[osxfuse]:https://osxfuse.github.io/
[sshfs]:https://github.com/osxfuse/osxfuse/wiki/SSHFS
[atom]:https://atom.io/
[gfxcardstatus]:https://gfx.io/
[android-file-transfer]:https://www.android.com/filetransfer/
[Google Chrome]:https://www.google.com/chrome/
[VMware Fusion 7]:http://www.vmware.com/products/fusion.html
[Python]:https://www.python.org/
[pip]:https://pypi.python.org/pypi/pip
[Ruby]:https://www.ruby-lang.org/en/
[Gems]:https://rubygems.org/
[Go]:https://golang.org/
[Bash]:https://www.gnu.org/software/bash/
[Vim]:http://www.vim.org/
[Neovim]:https://neovim.io/
[AWS CLI]:https://aws.amazon.com/cli/
[Vagrant]:https://www.vagrantup.com/
[Packer]:https://www.packer.io/
[Terraform]:https://www.terraform.io/
[Ansible]:https://www.ansible.com/
[Docker]:https://www.docker.com/
[Atlas]:https://www.hashicorp.com/atlas.html
[Homebrew / Github]:https://github.com/blog/1509-personal-api-tokens
[vimSimple]:https://github.com/todd-dsm/vimSimple
[python rope]:https://github.com/python-rope/rope
[JSON]:http://www.json.org/
[structured backups]:https://github.com/todd-dsm/rsync-backups