Win10-64bit has built-in Linux subsystem (WSL).

Currently does not work as 64bit version of e4thcom is required. reports "cannot execute binary file: Exec format error". to see info about the binary: `file e4thcom-0.6.3`

[WSL Serial Ports](https://blogs.msdn.microsoft.com/wsl/2017/04/14/serial-support-on-the-windows-subsystem-for-linux/)

A suggested work around for running 32bit (i386) Linux binaries is described [here](https://github.com/Microsoft/WSL/issues/2468#issuecomment-374904520)).
 
    sudo dpkg --add-architecture i386
    sudo apt-get update
    sudo apt-get dist-upgrade

    sudo apt-get install g++-multilib
    sudo apt-get install libncurses5:i386
    sudo apt-get install libc6:i386 libgcc1:i386 gcc-4.8-base:i386 libstdc++5:i386 libstdc++6:i386
    sudo apt-get install lib32z1 lib32ncurses5 lib32ncursesw5 lib32ncursesw5-dev 

To use it I had to install Debian. Sadly didn't work - still reports "cannot execute binary file: Exec format error". 

Oddly maybe it is running su:


      sudo ./e4thcom-0.6.3
      ./e4thcom-0.6.3: 1: ./e4thcom-0.6.3: Syntax error: word unexpected (expecting ")")

---

- [Install Windows System for Linux](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/) (WSL) from control panel->programs->features.
- Install a linux distribution from the windows store. (WSL does not actually include linux)
- download E4thcom
- `win+R bash` to start bash
- `tar -zxvf /mnt/c/users/????/????/e4thcom-0.6.3.tar.gz`
- `cd e4thcom-0.6.3`
- `./e4thcom-0.6.3`

start from windows with a shortcut "wsl ?????
