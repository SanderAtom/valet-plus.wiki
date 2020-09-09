# Work in progress..

## PHP
#### Checks
1. Make sure you are running the correct valet-php version
```
which php
```
This should print:
```
/usr/local/bin/php
```
If so: go to step 2.
#### Problems and solutions
1a. The path shows something like: `/usr/local/opt/valet-php@7.2/bin/php`:

 + Check `~/.bashrc` or `~/.zshrc` profiles and remove any direct paths to specific php versions, so remove lines like:
```
export PATH="/usr/local/opt/valet-php@7.2/bin:$PATH"
```
+ Open a new terminal window and go back to step 1.
#### Tips
- You always want `which php` to point to `/usr/local/bin/php` because that symlink is switched by Valet+ through brew when you use `valet use php 7.3` to switch php versions.
- Use `echo $PATH` to quickly check the order of paths being used or if there are any direct paths to specific php/mysql versions in there.

2. Make sure only one `valet-php@[version]` brew service is linked and running.
```
brew services list
```
Should show at least the following services:
```
Name          Status  User   Plist
dnsmasq       started root   /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
mailhog       started sander /Users/sander/Library/LaunchAgents/homebrew.mxcl.mailhog.plist
mysql@5.7     started sander /Users/sander/Library/LaunchAgents/homebrew.mxcl.mysql@5.7.plist
nginx         started root   /Library/LaunchDaemons/homebrew.mxcl.nginx.plist
valet-php@7.2 started root   /Library/LaunchDaemons/homebrew.mxcl.valet-php@7.2.plist
```