# What's this?

A dumb attempt to build ancient mule-1.1 on the latest NetBSD (and Linux), including non-x86 archtectures.

## How to build

[Gentoo portage emacs-18.59 ebuild](https://gitweb.gentoo.org/repo/gentoo.git/tree/app-editors/emacs/emacs-18.59-r12.ebuild#n45) says:
> autoconf? What's autoconf? We are living in 1992. ;-)

### NetBSD

```
% su
# export PKG_PATH=http://ftp.NetBSD.org/pub/pkgsrc/packages/NetBSD/`uname -p`/`uname -r`/All
# pkg_add -v git-base mozilla-rootcerts ja-FreeWnn-lib Canna-lib
# /usr/pkg/sbin/mozilla-rootcerts install
# exit
% git clone https://github.com/tsutsui/mule1.1-netbsd mule-1.1
% cd mule-1.1
% cp src/config.h-netbsd src/config.h
% cp src/mconfig.h-netbsd src/mconfig.h
% vi src/mconfig.h
 [ edit to enable/disable EGG (wnn) and CANNA (and CANNA3_7) etc. ]
% make
% su
# make install
```

### debian / ubuntu / Raspbian

```
% sudo apt update
% sudo apt upgrade
% sudo apt install make gcc libx11-dev xfonts-base ncurses-dev libwnn-dev libcanna1g-dev git 
% git clone https://github.com/tsutsui/mule1.1-netbsd mule-1.1
% cd mule-1.1
% cp src/config.h-linux src/config.h
% cp src/mconfig.h-linux src/mconfig.h
% vi src/mconfig.h
 [ edit to enable/disable EGG (wnn) and CANNA (and CANNA3_7) etc. ]
% make
% sudo make install
```

On ubuntu on Windows WSL, you also need the following command to disable ASLR before 'make':
```
% sudo sh -c "echo 0 > /proc/sys/kernel/randomize_va_space"
```

See also a blog entry ["mule 1.1 on WSL ubuntu 18.04 LTS"](http://ch.nicovideo.jp/tsutsui/blomaga/ar1555573) for more details.

### ArchLinux

There is no package (even in AUR) for wnn or canna, so you need build them manually.
[Debian freewnn patches](https://packages.ubuntu.com/source/bionic/freewnn) and [Debian canna patches](https://packages.ubuntu.com/source/bionic/canna) might help.

```
% sudo pacman -Syu
% sudo pacman -S git base-devel libx11 xorg-fonts-misc
 [ manually install libwnn or libcanna ]
% git clone https://github.com/tsutsui/mule1.1-netbsd mule-1.1
% cd mule-1.1
% cp src/config.h-linux src/config.h
% cp src/mconfig.h-linux src/mconfig.h
% vi src/mconfig.h
 [ edit to enable/disable EGG (wnn) and CANNA (and CANNA3_7), adjust libwnn and libcanna paths etc. ]
% make
% sudo make install
```
## Note

There is a report that [SKK](http://openlab.ring.gr.jp/skk/index.html) [7.18](http://openlab.ring.gr.jp/skk/maintrunk/museum/) also works with mule 1.1.