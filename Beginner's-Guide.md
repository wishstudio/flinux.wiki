Welcome to Foreign Linux. This guide is for helping new users easily start their journey of Foreign Linux.
Foreign Linux is still in early stage. It is intended for use with professionals with moderate Linux knowledge. Users not familiar with a terminal based Linux environment are not encouraged to use it at this point.
Before you start please be aware that this is experimental software. Back up your data before you use it.

## System requirements
Foreign Linux should run on any 32-bit or 64-bit Windows editions since Windows 7. Windows 8 or later is recommended as multi threading requires Windows 8. Foreign Linux makes use of many new APIs shipped since Windows 7. Thus Windows versions before 7 will never be supported.

I have tested Foreign Linux on 64-bit Windows 8, 8.1 and 10, and once on 32-bit Windows 7. If there are any issues on your version please let me know.

## Acquire archive
Foreign Linux is a translator for running Linux applications on Windows. But it is not a system or distribution. To make use of it, you have to acquire native Linux software. This initial bootstrapping could be tricky (see [here](https://github.com/wishstudio/flinux/wiki/ArchLinux-installation-steps)).

To simplify this process, an archive is created and can be acquired [here](https://xysun.me/static/flinux-archlinux.7z). This archive contains a bootstrapped Arch Linux distribution with the latest Foreign Linux executable so you can use it out of the box.

## Enter the environment
After extracting the archive, you can simply double click the "run_bash.cmd" batch script to enter the Arch Linux environment. Now you can walk around by invoking your favorite Linux commands. Don't be surprised if something crashes out. You may soon notice the default Arch Linux installation does not contain many useful stuff, we have to use the package manager to install additional software.

## Configure pacman mirror
For convenience, the mirror for pacman is preconfigured to the default worldwide mirror. You may change this by editing "/etc/pacman.d/mirrorlist". You can uncomment an existing server or add a local one.

## Use pacman
You can now use pacman to manage packages in the system. Use "pacman -Syu" to synchronize package database. Use "pacman -S <pkgname>" to install a package. For more details about how to use pacman, visit its [official wiki page](https://wiki.archlinux.org/index.php/pacman).

## Use Xorg applications
To run X applications you will need a native X server for Windows. [Xming](http://http://www.straightrunning.com/XmingNotes/) or [Vcxsrv](http://sourceforge.net/projects/vcxsrv/) is recommended for this purpose.

flinux is configured to automatically set a correct DISPLAY environment variable for local X server connection. You just need to open X server first, then run any X applications from the command line, and it should work.