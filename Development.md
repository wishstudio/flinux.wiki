## Development resources
* [Development plan](https://github.com/wishstudio/flinux/wiki/Development-Plan)
* [Features](https://github.com/wishstudio/flinux/wiki/Features)
* [Incompatibilities](https://github.com/wishstudio/flinux/wiki/Incompatibilities)
* [ArchLinux installation steps](https://github.com/wishstudio/flinux/wiki/ArchLinux-installation-steps)
* [Add a system call](https://github.com/wishstudio/flinux/wiki/Add-a-system-call)
* [Dynamic binary translation](https://github.com/wishstudio/flinux/wiki/Dynamic-Binary-Translation)

## Compilation
This project should be straightforward to compile as it is a Visual Studio project. Make sure you have Visual Studio 2013 Community at least. 
If you have other issues, please let me know.

## Source tree structure
```
binfmt/: ELF format definitions
common/: Linux kernel headers (reorganized)
dbt/: Dynamic binary translator
lib/: Core data structures and library functions
fs/: Virtual file system handlers
syscall/: Implementation of most system calls
```