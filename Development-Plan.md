This page lists the current implementation plan for major missing functions.
Some parts are missing, feel free to add your ideas.

## Process management
This needs be done for signals for work, but I haven't investigated what's the best way to implement.

* Shared memory structure for managing process table.
* Handle process groups, sessions, controlling terminals. May consider Windows Job objects.

## Signal handling
* Use a separated thread for receiving signals as in Cygwin. Are there better alternatives?
* Design (thread-safe) data structures for broadcasting and storing incoming signals.
* Make dbt handle arbitrary interruption of execution. Signals may come when we're inside a SIEVE, or inside any trampolines. It must correctly rollback or continue to a stable point to be able to run signal handlers in dbt.
* Make all the system calls signal aware, and responding to signals correctly (return EINTR or restart).

## Multi threading
* Make the entire kernel thread-safe. We can conservatively use coarse grained locks in the first place, then move to fine grained locks or lock free solutions to improve performance.
* Support multi threading in dbt. Per literature review I think using thread local code caches is the best way to go. It is not very hard but things like cache memory management should be addressed first.

## Pseudo file systems (/dev, /proc, etc)
* Implement a framework for such file systems, which should implement common vfs system calls, and provide support for easily adding files/directories.
* Implement /proc/* directories, especially /proc/self and /proc/*/fd/*.
* Implement /dev/* devices.

## Self-modifying code
Support self-modifying code is an important but difficult task for making dbt working with all kinds of applications. It is even harder when multi-threading is implemented.

* Support code flushing. The code is there, but it is not safe to clear the cache in a system call (or even worse, in a signal handler). Coarse grained flushing should be easy. Fine grained is much harder.
* Support code unloading. It is a simple case of SMC and could be easily caught in munmap() and friends.
* Support arbitrary self-modifying code. ***Read papers first.***
