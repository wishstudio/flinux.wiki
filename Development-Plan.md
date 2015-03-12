This page lists current major development plans for subsequent versions.

## 0.2
* Process management: Basic process management capabilities. Should at least handle process groups and controlling terminals. These are required for signal handling to work.
* Signal handling: Make the dbt capable of handling signals. All system calls must be checked to be signal safe. Return EINTR or restart appropriately.

## 0.3
* VFS: Add proper support for kernel pseudo file systems. Implement bits of /dev and /proc file systems.
* dbt: Support for code unloading (a simple case of self modifying code). Should handle munmap() requests and find out which parts of code cache should be flushed out, and keep the remaining coherent.

## 0.4
* Multi-threading: Must make the entire kernel thread-safe.
