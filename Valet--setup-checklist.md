# Work in progress..

## PHP
### Step 1
Make sure you are running the correct valet-php version
```
which php
```
This should print:
```
/usr/local/bin/php
```
If so: go to step 2.
##### Problems and solutions
1a. The path shows something like: `/usr/local/opt/valet-php@7.2/bin/php`:

- Open `~/.bashrc` (or `~/.zshrc` if you use `Oh My ZSH!`) and remove any direct paths to specific valet-php and mysql versions, so remove lines like:
```
export PATH="/usr/local/opt/valet-php@7.2/bin:$PATH"
export PATH="/usr/local/opt/mysql/bin:$PATH"
```
- Open a new terminal window and go back to step 1.

1b. The path shows something like: `/usr/bin/php`
- Use `echo $PATH` and make sure at least the following paths are included, in this order:
`/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/[username]/.composer/vendor/bin`
- Go to step 2 to verify that a `valet-php` version is linked.
##### Tips
- You always want `which php` to point to `/usr/local/bin/php` because that symlink is switched by Valet+ through brew when you use `valet use php 7.3` to switch php versions.
- Use `echo $PATH` to quickly check the order of paths being used or if there are any direct paths to specific php/mysql versions in there.

### Step 2
Make sure only one `valet-php@[version]` brew service is linked and running.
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