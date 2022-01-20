# MANUAL STEPS

1. Install Install [Xcode Command Line Tools]: `xcode-select --install`
2. Accept Agreement (guest GUI)
3. Additionally, grant the [Terminal Full Disk Access]; I'm not sure what Apple hopes to gain with this annoyance.

_**NOTE**_: There doesn't seem to be a method to automate the install. If anyone knows how to do this please let me know.

## Install Prep Script

[install-prep.sh] performs a few simple tasks

1. It creates a admin/log directory: `~/.config/admin/logs`. All logging output will be stored here.
2. Installs all OS Updates to current.
3. Saves a snapshot of all apps installed to this point:

```sh
findmy f '*pre*.log'
/Users/vagrant/.config/admin/logs/apps-find-all-pre-install.log
/Users/vagrant/.config/admin/logs/apps-home-dot-dirs-pre-install.log
/Users/vagrant/.config/admin/logs/apps-paid-pre-install.log
/Users/vagrant/.config/admin/logs/apps-pkgutil-pre-install.log

```

TEST:
```sh
sudo gcc --version
Configured with: --prefix=/Library/Developer/CommandLineTools/usr --with-gxx-include-dir=/usr/include/c++/4.2.1
Apple LLVM version 9.0.0 (clang-900.0.39.2)
Target: x86_64-apple-darwin16.7.0
Thread model: posix
InstalledDir: /Library/Developer/CommandLineTools/usr/bin
```

That's pretty much it. _**Rebooting**_ is necessary.


[install-prep.sh]:https://github.com/todd-dsm/mac-ops/blob/master/tools/install-prep.sh
[Xcode Command Line Tools]:http://railsapps.github.io/xcode-command-line-tools.html
[Terminal Full Disk Access]:https://appletoolbox.com/seeing-error-operation-not-permitted-in-macos-mojave/#How-To_Grant_An_App_or_Terminal_Full_Disk_Access