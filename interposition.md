===== Interposition =====
**Interposition** is a programming technique where a target library inserts itself between an application and a auxiliary library so that calls to a function from the auxiliary library are routed through the target library. In the [[SBMA|home]] library, interposition is used to make the [[SBMA|home]] library a drop in replacement for the dynamic memory allocation functionalities provided by the standard C library. In other words, all that is necessary to enable the use of the [[SBMA|home]] dynamic memory allocation functionalities is to link with the [[SBMA|home]] library, everything else is completely transparent to the application developer. The implementation of the interposed functions (_hooks_) can be found in `hooks.c`. Although no function definitions are provided by the `sbma.h` header file, each of the hooks is accompanied by a function of the form `libc_hook`, which is an interface directly to the standard C library implementation.

Functions necessarily interposed:
  * `malloc`
  * `calloc`
  * `realloc`
  * `free`
  * `memcpy`
  * `memmove`
  * `stat`
  * `open`
  * `read`
  * `write`
  * `fread`
  * `fwrite`
  * `mlock`
  * `mlockall`
  * `msync`