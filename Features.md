This page describes the implemented and missing features in a technical perspective.

## Implemented features
* Copy on write efficient fork() implementation
* 4K page allocation and on-demand paging for mmap()
* Dynamically and statically compiled executables
* Native hard links and emulated symbolic links
* Interprocess shared pipes
* Xterm-like terminal emulation on Win32 console
* Client side socket functions
* Some basic virtual devices (/dev/null, /dev/random, and /dev/urandom)

## Missing features
* Process management
* Signals
* POSIX file operations (atomic renaming, file locking, file permissions, etc)
* Multithreading
* tty and ptys
* /proc file system
* Server side socket functions (listen, bind, etc), raw sockets, and socket sharing
