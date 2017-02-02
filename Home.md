Welcome to the mac-ops wiki!

Please keep in mind this build is for me - and me alone. Configuring someone's laptop for them is like buying them clothing or art. It's a nice thing to do _in theory_ but it rarely ever works out.

It may not make sense to use this - as is. Rather, perhaps to fork it and make it your own. For those shell script purists, this is only a sketch. Eventually it will all be trashed in favor of Ansible automation. These are the broad strokes of the script:

* Install Homebrew:
 * Tap Homebrew binaries

Configure base shell options:
* `~/.bash_profile`
* `~/.bashrc`
* and some helper functions and aliases as well.


Install the GNU programs and then set environment to favor them. There are more details on the [Requirements] wiki page.

Install some programming tools and languages; vim, Python, git, etc.

Install common DevOps tools.

Then configure shell options for each.


Afterwards it installs some helper utilities that we just can't live without, like nmap, sipcalc, etc.

It pulls my custom Vim [configuration]. Is for me after all :-). This section can be easily replaced for your specs.

Configures the macOS
* Gets rid of some annoying features. 
* Sets others for convenience.
* Covers a little security - very little.


Close to the end it saves all the app/program changes and begins restoring your data - providing you have a [proper backup].

At the end messages are printed to the user about what do next. On a Mac there is always some stuff you can't automate or it's just not practical to automate during the first version. This stuff will be manual `:-|`

Afterwards reboot for Java and Wireshark.

That's it - your Mac is ready to use. Get back to work :-)


[Requirements]:https://github.com/todd-dsm/mac-ops/wiki/Requirements
[configuration]:https://github.com/todd-dsm/vimSimple
[proper backup]:https://github.com/todd-dsm/rsync-backups