### WARNING: the Makefile is almost "universal",  
## BUT  
it needs **GNU make**: on FreeBSD, OpenBSD, NetBSD, DragonFly and Solaris use `gmake` instead of `make` (on macOS `make` is fine).

```
wget http://www.francocorbelli.it/Makefile -O Makefile
```

_Put the Makefile and zpaqfranz.cpp in the same folder, then..._
```
make
make install
```

### Targets (Makefile build 1.6)
| target | what |
|---|---|
| `make` (`all`, `build`) | compile zpaqfranz (JIT and `-DHWSHA2` only on x86/amd64, `-DNOJIT` everywhere else) |
| `make static` | static build, **without SFTP and without mount** (NAS, containers, rescue) |
| `make nointel` | force the build without JIT (even on Intel) |
| `make debug` | debug build (`-g -O0 -Wall -Wextra`) |
| `make install` | install into `$(PREFIX)/bin` (default `/usr/local/bin`), plus a `dir` symlink if the name is free |
| `make install-clean` | compile, install, then remove the local binary |
| `make install-nointel` | install without JIT |
| `make uninstall` | remove zpaqfranz (and the `dir` symlink) |
| `make test` | build, then `./zpaqfranz autotest -all` |
| `make test-nointel` | the same on the no-JIT build |
| `make check` | show the configuration (compiler, flags, JIT, SFTP, mount) |
| `make clean` | delete the local binary |
| `make nightly` | download the nightly source (risky!) |
| `make download` | download the latest official release from www.francocorbelli.it |
| `make downloads` | download the stable source from GitHub (https) |
| `make help` | the list |

### Options
| option | what |
|---|---|
| `ENABLE_SFTP=no` | build without SFTP (default: yes, adds `-DSFTP`; on Linux and Solaris also `-ldl`) |
| `ENABLE_ZPAQMOUNT=yes` | build the [mount](Command-mount) command (default: no, adds `-DZPAQMOUNT`; needs FUSE) |
| `FUSE_CFLAGS=... FUSE_LIBS=...` | FUSE by hand, where `pkg-config` has no fuse3 |
| `CROSS_COMPILE=prefix-` | cross-compile (ex. `aarch64-linux-gnu-`) |
| `PREFIX=...`, `BINDIR=...`, `DESTDIR=...` | install directories |
| `CXXFLAGS=...` | default `-O3` (`-Wall -pthread` are always added) |

FUSE for `ENABLE_ZPAQMOUNT=yes`: FUSE 3 via `pkg-config fuse3`; OpenBSD uses the FUSE 2 of the base system (`-lfuse`); without a fuse3.pc macOS (macFUSE, FUSE-T) and the BSDs look in `/usr/local`, Linux uses `-lfuse3`.

### What the Makefile adds by itself
- macOS (Darwin): `-std=c++11` (Apple clang up to 15 defaults to C++98)
- Solaris (SunOS): `-DSOLARIS -lkstat`
- ppc: `-DANCIENT -DBIG`; sparc: `-DALIGNMALLOC`; mips: `-DBIG`
- x86/amd64 (x86_64 amd64 i386 i686 i86pc): `-DHWSHA2`; everything else: `-DNOJIT`

### Examples
```
make ENABLE_ZPAQMOUNT=yes
make static
make CROSS_COMPILE=aarch64-linux-gnu-
gmake install
```

See also [How to Build](Quickstart-How-to-Build) for building by hand.
