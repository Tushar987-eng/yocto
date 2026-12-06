# Homework 1: cross-compiled hello and shared library

## Toolchain
- Bootlin aarch64, glibc, stable 2026.08-1 (GCC 15.3.0), prefix `aarch64-linux-`
- https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz
- Host: x86-64, Ubuntu 24.04

## Build command
From the repository root, with the toolchain extracted there:

    export PATH="$PWD/aarch64--glibc--stable-2026.08-1/bin:$PATH"
    export CROSS_COMPILE=aarch64-linux-
    cd hello-shared
    make clean
    make

The full command list is in commands.txt and the clean-build log is in build.log.

## Runtime loader choice
An `$ORIGIN`-based runtime search path (`-Wl,-rpath,'$ORIGIN'`), so
`LD_LIBRARY_PATH` is not needed. The reasoning is in the last answer below.

## Problems solved
- The library was linked as a program ("undefined reference to main"):
  `-shared` was missing, and then placed after `-o`. It has to come before `-o`.
- "cannot find -llibmessage.so": `-l` takes the short name, so it is `-lmessage`,
  plus `-L.` so the linker searches the project directory.
- `make -j` and `make hello` failed because hello did not depend on the library.
  I added libmessage.so as a prerequisite of hello and used `$(OBJS)` instead of
  `$^` in the recipe, so it is still linked by name only.
- Editing message.h did not trigger a rebuild. I added `-MMD -MP` and an
  `-include` of the generated .d files.
- I first put the outputs in build/bin and build/lib with `$ORIGIN/../lib`. I
  moved them to the project directory with `$ORIGIN`, because the two files must
  work side by side.

## Optional run (QEMU user-mode emulation, not real hardware)

    qemu-aarch64 -L <toolchain>/aarch64-buildroot-linux-gnu/sysroot ./hello
    Hello from a shared library!

## Questions

[Question] Which compiler option produces position-independent code, and why is it used for shared-library objects?
[Answer] The compiler option that produces position-independent code is -fPIC. 
It is used for shared library objects so that the shared library can be loaded dynamically at run time.
The library's load address is not known at build time and differs between processes, so code must not contain absolute addresses.
Position Independent code avoids having absolute addresses, hence enabling dynamic loading.

[Question] Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
[Answer] Cross-compilation tools make it possible for a program to be compiled on a particular system to be run on another system.
In our case, the compiler runs on x86-64 machine but emits AArch64 machine code, the x86-64 machine cannot understand it.
Hence, we got error : "Exec format error" because of the same reason.

[Question] Which NEEDED entry in hello records its dependency on your library?
[Answer] The shared library : libmessage.so

[Question] Where is print_message undefined, and where is it defined?
[Answer] print_message is defined in libmessage.so as it contains its implementation and 
it is not defined in hello executable as its implementation is supposed to come from the shared library at runtime.

[Question] Which library supplies the C output routine used by message.c?
[Answer] libc.so provides the C output routine used by message.c

[Question] How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?
[Answer] I use an $ORIGIN-based runtime search path. hello is linked with
-Wl,-rpath,'$ORIGIN', which stores "RPATH [$ORIGIN]" in its dynamic section
(see readelf -d hello). At run time the dynamic loader replaces $ORIGIN with
the directory that contains hello and looks there for the NEEDED library
libmessage.so. So the program works on any machine as long as both files are
copied into the same directory: no absolute path from my host is stored, and
LD_LIBRARY_PATH does not need to be set. The -L. -lmessage options are used
only by the linker at build time and play no part at run time.