# Install Prep Script
[install-prep.sh] performs a few simple tasks

1. It creates a admin/log directory: `~/.config/admin/logs`. All logging output will be stored here.
2. Installs all OS Updates to current.
3. Installs [Xcode Command Line Tools]
3. Saves a snapshot of all apps installed to this point:
```bash
findmy f '*pre*.log'
/Users/vagrant/.config/admin/logs/apps-find-all-pre-install.log
/Users/vagrant/.config/admin/logs/apps-home-dot-dirs-pre-install.log
/Users/vagrant/.config/admin/logs/apps-paid-pre-install.log
/Users/vagrant/.config/admin/logs/apps-pkgutil-pre-install.log

```

Be _**SURE**_ to reboot afterwards; it's necessary.

That's pretty much it.








[install-prep.sh]:https://github.com/todd-dsm/mac-ops/blob/master/tools/install-prep.sh
[Xcode Command Line Tools]:http://railsapps.github.io/xcode-command-line-tools.html