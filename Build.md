* CMake 3.8 or higher
* C++ Compiler with C++17 support:
  * Clang 5 or higher
  * GCC 7.2 or higher (`optional,string_view` require libstdc++7 or higher)
  * MSVC 2017 or higher (included with VS2017 Build Tools)

See [[Getting-started]] for recommended configuration options for common systems.

You may append `-G Ninja -DCMAKE_CXX_LINK_FLAGS=-fuse-ld=lld -DCMAKE_CXX_COMPILER=clang++`

## CMake Options

* `-DCMAKE_BUILD_TYPE=(Debug|MinSizeRel|Release|RelWithDebInfo)`

  Default: Release
  Set the build type. The most important ones are Debug and Release.

* `-DSYSTEM_CLANG=(ON|OFF)`

  Default: OFF
  Enable `SYSTEM_CLANG` if you want to link ccls against a system/local Clang instead of downloading Clang from releases.llvm.org during the configure process. You will probably need to install `libclang-*-dev` and `llvm-*-dev` packages (or equivalent) in order to have the correct libraries.

  ```zsh
  % cmake -H. -BRelease -DCMAKE_INSTALL_PREFIX=/usr -DSYSTEM_CLANG=On
  % cmake --build Release
  ```

  You can also use the option to use a downloaded and unpacked clang+llvm archive:
  ```zsh
  cmake -GNinja -H. -BBundled -DSYSTEM_CLANG=on -DCMAKE_PREFIX_PATH=$PWD/build/clang+llvm-7.0.0-x86_64-linux-gnu-ubuntu-14.04
  ```

  cmake will download the releases.llvm.org archive for you. If you want to download it manually:
  ```zsh
  rm -r Release
  mkdir Release
  cd Release
  # download clang+llvm-6.0.1-x86_64-linux-gnu-ubuntu-16.04.tar.xz, verify with sha256sum and put it here
  tar xf clang+llvm-6.0.1-x86_64-linux-gnu-ubuntu-16.04.tar.xz
  cd ..
  # cmake -H. -BRelease ...
  ```

* `-DCMAKE_CXX_COMPILER=/usr/bin/clang++`

Build ccls with `/usr/bin/clang++`. You may use the absolute path of `Release/clang+llvm-*/bin/clang++` after clang+llvm archive is downloaded and extracted.

* `-DCLANG_USE_BUNDLED_LIBC++=on`

  `clang+llvm*` downloaded from releases.llvm.org also provides libc++ libraries.
  This can be used on FreeBSD, but probably does not work on Linux due to conflict of libstdc++ (linked by clang+llvm libraries) and libc++.

  ```zsh
  # If your clang++ is old, you may rerun this command with clang++ replaced to
  # the absolute path of bundled/clang+llvm-*/bin/clang++
  cmake -H. -Brelease -G Ninja -DCMAKE_CXX_COMPILER=clang++ -DCLANG_USE_BUNDLED_LIBC++=on
  ```

* `-DCMAKE_PREFIX_PATH="custom_install_path"`

  When you want to use a system installed Clang but it is not installed into any
  default CMake search location (for example if you built LLVM from source) you
  can tell CMake where to search by adding search paths to `CMAKE_PREFIX_PATH`.
  CMake searches the paths in `CMAKE_PREFIX_PATH` for 'include' and 'lib'
  subdirectories containing the required Clang headers and libraries. For example,
  to use a system installation of Clang on Windows you can add the following
  option: `-DCMAKE_PREFIX_PATH="C:/Program Files/LLVM"`.

  You may add directories for `include` and `lib` separated by a `;`, e.g. to use trunk clang:
  `-DCMAKE_PREFIX_PATH="$HOME/Dev/llvm/release;$HOME/Dev/llvm/tools/clang"`

* `-DUSE_SHARED_LLVM=on`

  Link against `libLLVM.so` instead of `libLLVMSupport.a libLLVMDemangle.a ...` This makes linking faster and the executable significantly smaller.

## Windows

The Windows archive on releases.llvm.org does not contain library headers, since ccls uses Clang C++ APIs, it is not possible to build ccls with these releases. You have to either:

1. Build LLVM+Clang by yourself with your favorite toolchain.
2. Get prebuilt LLVM+Clang from other sources.

For 2, one possible way is use MSYS2, in MSYS2 MinGW 64-bit shell:

```
pacman -S mingw-w64-x86_64-clang mingw-w64-x86_64-cmake mingw-w64-x86_64-jq mingw-w64-x86_64-ninja mingw-w64-x86_64-ncurses
mkdir build
cd build
cmake .. -G Ninja  -DSYSTEM_CLANG=ON -DCMAKE_CXX_FLAGS=-D__STDC_FORMAT_MACROS
cmake --build  .
```

Building ccls with MSVC 2017 and locally built LLVM+Clang on Windows does not work right now, contributions welcome.

`-D__STDC_FORMAT_MACROS` is because otherwise `mingw-w64-headers/crt/inttypes.h` does not define `PRIu64`.

## Link against clang+llvm libraries compiled from source

* `include/llvm/Config/config.h`
* `include/clang/Config/config.h`
* `lib/libclangIndex.so`
* `lib/libLLVM{Support,...}.so` or `lib/libLLVM{Support,...}.a` or `lib/libLLVM.so`

MaskRay's config (building trunk LLVM at `~/llvm/Release/`):

```zsh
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

```zsh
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
