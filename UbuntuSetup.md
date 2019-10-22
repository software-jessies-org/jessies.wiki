# Ubuntu Setup

## What is Ubuntu?

Ubuntu is a Debian-based GNU/Linux distribution. You can read more about it on the [Ubuntu home page](http://www.ubuntu.com), but this page assumes you know what it is and have already decided that you want it. If you're looking for a Linux that mostly "just works", keeps relatively up-to-date (with a regular new release every six months), and is relatively free of breakage, Ubuntu is a great choice.

## Installation

Install Ubuntu 18.04 LTS or later. The rest of this document, unless otherwise stated, applies specifically to this release.

## Development packages

Ubuntu is primarily aimed at users, and is missing many of the packages developers take for granted.
```
# For remote use via SSH:
sudo apt-get -y install openssh-server

# For general development:
sudo apt-get -y install build-essential ruby ri clang
# For X11 development:
sudo apt-get -y install x-dev libx11-dev
# For building yacc parsers:
sudo apt-get -y install bison
# For building Python programs that have C extensions:
sudo apt-get -y install python-dev

# For building packages:
sudo apt-get -y install alien fakeroot

# For editing and spelling checking:
sudo apt-get -y install exuberant-ctags iamerican

# For capturing/analyzing network traces:
sudo apt-get -y install wireshark

# For C/POSIX man pages:
sudo apt-get -y install manpages-dev glibc-doc
```

For Java, you can use the Ubuntu package:
```
sudo apt-get -y install default-jdk
```
