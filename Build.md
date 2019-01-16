Some distributions package a pre-built version of **ccls**.  See the
system-specific sections below if you'd like to investigate that.

Otherwise, you'll need to build **ccls** from source.  You will need:

* The source code for **ccls**.
* [CMake](https://cmake.org/) 3.8 or higher.
* A C++ compiler with C++17 support:
  * Clang 5 or higher.
  * GCC 7.2 or higher (`optional,string_view` require libstdc++7 or higher)
  * MSVC 2017 or higher (included with VS2017 Build Tools)
* On POSIX systems, either GNU make or Ninja (optional on other systems)

The simplest/quickest build with all defaults (only for POSIX systems) is:

```sh
git clone --depth=1 --recursive https://github.com/MaskRay/ccls
cd ccls
cmake -H. -BRelease -DCMAKE_BUILD_TYPE=Release
cmake --build Release
```

The resulting executable will be `Release/ccls`.

See below for other CMake options available for customizing the build, hints
for your system, as well as methods of obtaining and locating Clang+LLVM.

## CMake Options

* `-G ('Unix Makefiles'|Ninja|Xcode|'Visual Studio 2017 x64')`

  Choose a specific CMake generator (build tool).  Use `cmake --help` to see
  your choices (not all options are available on all systems).  If not
  specified CMake will choose an appropriate option for your system.

* `-DCMAKE_BUILD_TYPE=(Debug|MinSizeRel|Release|RelWithDebInfo)`

  Default: **Release**

  Set the build type. The most important ones are **Debug** and **Release**.

* `-DCMAKE_CXX_COMPILER=<compiler>`

  Build **ccls** with the C++ compiler `<compiler>`.  If not specified CMake
  will search for an appropriate C++ compiler.

* `-DCMAKE_CXX_FLAGS=<flags>`

  Use extra compiler flags `<flags>` when compiling **ccls**.  See the
  system-specific sections below for some suggestions.

* `-DCMAKE_INSTALL_PREFIX=<dir>`

  Default: **/usr/local**

  Set the install location.  See [[Install]] for more details.

* `-DUSE_SHARED_LLVM=(ON|OFF)`

  Default: **OFF**

  Link against `libLLVM.so` instead of static LLVM libraries.  This makes
  linking faster and the executable significantly smaller but the **ccls**
  binary will need access to `libLLVM.so` at runtime as well as link-time.

* `-DCLANG_USE_BUNDLED_LIBC++=(ON|OFF)`

  Default: **OFF**

  Clang provides libc++ libraries.  This option forces **ccls** to link with
  these libraries.  This can be used on FreeBSD, but likely won't work on
  Linux due to conflict of libstdc++ (linked by clang+llvm libraries) and
  libc++.

* `-DLLVM_ENABLE_RTTI=(ON|OFF)`

  Default: **OFF**

  Some system-supplied versions of `libLLVM` enable RTTI in which case
  **ccls** must as well: use `-DLLVM_ENABLE_RTTI=ON`.  See the system-specific
  sections below.

## Choosing Clang+LLVM

**ccls** requires LLVM and Clang. There are many ways they can be obtained.

* `-DSYSTEM_CLANG=(ON|OFF)`

  Default: **OFF**

  The default behavior of CMake is to download a pre-built binary of Clang.
  If you prefer a different approach add `-DSYSTEM_CLANG=ON` and choose a
  method below.

### System Clang+LLVM

If you want to link against a version of Clang+LLVM already installed on your
system you will need to install `libclang-*-dev` and `llvm-*-dev` packages (or
equivalent) in order to have the correct libraries.  If they are installed
into the standard locations for our system, CMake will locate them.

Use `-DSYSTEM_CLANG=ON`.

* `-DCMAKE_PREFIX_PATH=<path>`

  CMake searches the paths in `CMAKE_PREFIX_PATH` for `include` and `lib`
  subdirectories containing the required Clang headers and libraries, e.g.

  `-DSYSTEM_CLANG=ON -DCMAKE_PREFIX_PATH=/usr/local/llvm70`

  You may add multiple directories for `include` and `lib` separated by a `;`.

### Alternate Clang+LLVM

If you wish to download and unpack Clang yourself rather than having CMake do
it for you, or if you want to build Clang+LLVM from source, or if CMake can't
find your installation of Clang+LLVM for any other reason, set the
`CMAKE_PREFIX_PATH` CMake variable to point to the correct location:

Similar as System Clang+LLVM, `-DSYSTEM_CLANG=ON -DCMAKE_PREFIX_PATH=clang+llvm-7.0.0-x86_64-linux-gnu-ubuntu-16.04`

## GNU/Linux

* On GNU/Linux distributions with older versions of glibc (older than
  2013-04-25), such as Red Hat EL 6.x, you may need to add the `-D__STDC_FORMAT_MACROS` option to `CMAKE_CXX_FLAGS`:

  `-DCMAKE_CXX_FLAGS=-D__STDC_FORMAT_MACROS`

### Arch Linux

To install pre-built **ccls**, use
[aur/ccls-git](https://aur.archlinux.org/packages/ccls-git).

To build **ccls** on Arch Linux with system Clang+LLVM, you will need to add
`-DLLVM_ENABLE_RTTI=on -DUSE_SHARED_LLVM=on`.

`extra/clang` and `extra/llvm` provide `/usr/lib/{libclangAST.so,libLLVM*.a,libLLVM.so}`.
`libclangAST.so` needs `libLLVM.so` and there would be a conflict if `libLLVM*.a` (instead of `libLLVM.so`) are linked. See https://bugs.archlinux.org/task/60512

### Gentoo Linux

To build **ccls** on Gentoo Linux with system Clang+LLVM, you will need to add
`-DLLVM_ENABLE_RTTI=on`.

### Debian / Ubuntu

To build from source you'll need `sudo apt install zlib1g-dev ncurses-dev`

On Ubuntu 16.04 install g++-7 via [these directions](https://gist.github.com/jlblancoc/99521194aba975286c80f93e47966dc5)

### Void Linux

To build **ccls** on Void Linux with system Clang+LLVM, you will need to add
`-DLLVM_ENABLE_RTTI=on`.

### Red Hat / CentOS

Older versions (6.x) use an older GNU libc which requires
`-DCMAKE_CXX_FLAGS=-D__STDC_FORMAT_MACROS`

## MacOS

To install **ccls** with Homebrew use https://github.com/twlz0ne/homebrew-ccls

To build from source you need MacOS 10.12 (Sierra) or higher to get a version
of Xcode with a sufficiently-new Clang.

To build using MacPorts Clang add CMake flags `-DSYSTEM_CLANG=on
-DCMAKE_CXX_COMPILER=clang++-mp-6.0
-DCMAKE_PREFIX_PATH=/opt/local/libexec/llvm-6.0 -DLLVM_ENABLE_RTTI=on
-DUSE_SHARED_LLVM=on`

With clang < 8, to make header completion work, use a [shell script wrapper](Install#shell-script-wrapper):
```sh
#!/bin/sh
exec /path/to/ccls/Release/ccls -init='{"clang":{"extraArgs":["-isystem", "/Library/Developer/CommandLineTools/usr/include/c++/v1"]}}' "$@"
```

See https://github.com/MaskRay/ccls/issues/191#issuecomment-453809905 for details.

## FreeBSD

* [devel/ccls](https://www.freshports.org/devel/ccls)
* With `devel/llvm70` add CMake flags `-DSYSTEM_CLANG=on
  -DUSE_SHARED_LLVM=on -DCMAKE_PREFIX_PATH=/usr/local/llvm70`
* To use the releases.llvm.org prebuilt archive and its libc++ add CMake flag
  `-DCLANG_USE_BUNDLED_LIBC++=on`

## Windows

The Windows archive on releases.llvm.org does not contain library headers.
Since **ccls** uses Clang C++ APIs, it is not possible to build **ccls** with
these releases.  You must either:

1. Build clang+llvm by yourself
2. Get prebuilt LLVM+Clang from other sources, e.g. MSYS2.

### Build clang+llvm by yourself

```sh
git clone https://git.llvm.org/git/llvm.git
git clone https://git.llvm.org/git/clang.git llvm/tools/clang

cd llvm
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl -DLLVM_TARGETS_TO_BUILD=X86
ninja -C Release clangFormat clangFrontendTool clangIndex clangTooling clang

# Download ccls
cd ccls
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang-cl -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="D:/llvm/Release;D:/llvm/Release/tools/clang;D:/llvm;D:/llvm/tools/clang"
ninja -C Release
```

### MSYS2

For 2, one possible way is use MSYS2, in MSYS2 MinGW 64-bit shell:

```
pacman -S mingw-w64-x86_64-clang mingw-w64-x86_64-cmake mingw-w64-x86_64-jq mingw-w64-x86_64-ninja mingw-w64-x86_64-ncurses
cmake -H. -BRelease -G Ninja  -DSYSTEM_CLANG=ON -DCMAKE_CXX_FLAGS=-D__STDC_FORMAT_MACROS
ninja -C Release
```

`-D__STDC_FORMAT_MACROS` is because otherwise `mingw-w64-headers/crt/inttypes.h` does not define `PRIu64`.

## Notes on compiling Clang+LLVM from source

* `include/llvm/Config/config.h`
* `include/clang/Config/config.h`
* `lib/libclangIndex.so`
* `lib/libLLVM{Support,...}.so` or `lib/libLLVM{Support,...}.a` or
  `lib/libLLVM.so`

MaskRay's config (building trunk LLVM at `~/llvm/Release/`):

```sh
git clone https://git.llvm.org/git/llvm.git
git clone https://git.llvm.org/git/clang.git llvm/tools/clang
cd llvm
# create a build directory named `Release/`
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DLLVM_ENABLE_LLD=ON -DLLVM_TARGETS_TO_BUILD=X86
ninja -C Release clangFormat clangFrontendTool clangIndex clangTooling
```

* Remove `LLVM_ENABLE_LLD` if you don't have lld (a much faster linker than bfd/gold) installed
* Remove `BUILD_SHARED_LIBS` if you want to build static libraries (`libclangIndex.a`) instead

Then build ccls with `-DSYSTEM_CLANG` and `-DCMAKE_PREFIX_PATH`:

```sh
cd ~/ccls
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=lld -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$HOME/llvm/Release;$HOME/llvm/Release/tools/clang;$HOME/llvm;$HOME/llvm/tools/clang"
ninja -C Release
```

`-DCMAKE_PREFIX_PATH=` is a `;`-separated list where you can find:

* `llvm`: llvm source
* `llvm/tools/clang`: clang source (`git clone https://git.llvm.org/git/clang.git`)
* `llvm/Release`: build directory. `include/` contains generated llvm header files, e.g. `include/llvm/Config/config.h`
* `llvm/Release/tools/clang`: build directory. `include/` contains generated clang header files, e.g. `include/clang/Config/config.h`

The cmake build system is expected to find these files:

```
# generated clang+llvm header files
~/llvm/Release/include/llvm/Config/config.h
~/llvm/Release/tools/clang/include/clang/Config/config.h
# libclangIndex.so
~/llvm/Release/lib/libclangIndex.so
# -resource-dir
~/llvm/Release/lib/clang/7.0.0
# clang+llvm libraries
~/llvm/Release/lib/libclangDriver.so
~/llvm/Release/lib/libLLVMSupport.so
...
```
