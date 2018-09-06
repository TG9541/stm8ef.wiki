Win10-64bit has built-in Linux subsystem (WSL).

Currently does not work as 64bit version of e4thcom is required - an (untested) work around for running 32bit (i386) Linux binaries is described [here](https://github.com/Microsoft/WSL/issues/2468#issuecomment-374904520)). 

- [Install Windows System for Linux](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/) (WSL) from control panel->programs->features.
- Install a linux distribution from the windows store. (WSL does not actually include linux)
- download E4thcom
- win+R bash to start bash
- tar -zxvf /mnt/c/users/????/????/e4thcomXXXX.tar.gz

start from windows with a shortcut "wsl ?????
