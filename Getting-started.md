### Outline

1. Build ccls / prebuilt binary (below)
2. Setup your editor
3. Project setup: generate `compile_commands.json` or `.ccls`

### Build the ccls language server

* Mac OS X: [homebrew-ccls](https://github.com/twlz0ne/homebrew-ccls)
* Arch Linux: [aur/ccls-git](https://aur.archlinux.org/packages/ccls-git)

For all others, below are the quick commands for the impatient. Detailed instructions can be found at [[Build]].

```zsh
git clone https://github.com/MaskRay/ccls --depth=1
cd ccls
git submodule update --init
cmake -H. -Brelease
cmake --build release
```

The executable is at `release/ccls`.

Additional notes: If your `libstdc++` is too old (no C++17 header files) or have an old GCC/Clang, you may use the `-DCLANG_USE_BUNDLED_LIBC++=on` command at [[Build]].

* FreeBSD 11, Linux with `clang+llvm<6`: `cmake -H. -Brelease -DCLANG_USE_BUNDLED_LIBC++=on`
* FreeBSD 12, Linux with newer libstdc++/clang/llvm (e.g. Arch Linux): `cmake -H. -Brelease -DSYSTEM_CLANG=on -DUSE_SHARED_LLVM=on`

### Setup your editor

Find your editor from the sidebar under the section "Editor configuration".

### Project setup

#### [[compile_commands.json]] (Best)

Remember to copy/symlink it to the project root.

#### `.ccls`

Another way is to create a file named `.ccls` located in the project root. ccls recursively finds source files and indexes them. `.ccls` can also exist in subdirectories which will affect the options in its subtree. *Notice* If you use emacs-ccls, read the document of `ccls-project-root-matchers` to locate the project root correctly.

If `%clang` is used, it expands to `clang/clang++` according to the extension name. Prefix options with `%c ` or `%cpp ` to make it specific to C or C++.

Example `.ccls`:

```
%clang
%c -std=gnu11
%cpp -std=gnu++14
-pthread

# Includes
-I/work/ccls/third_party
-I/work/ccls/another_third_party
# -I space_is_not_allowed
```
Note:
`.ccls` does not do *word splitting* or *command substitution* for you,
you cannot use space-separated arguments like `%cpp -std=gnu++14 -pthread`

### Linux

If your project uses `-std=c++1z` `-std=c++17`, you likely need to add `-D__cpp_deduction_guides=0 -Wno-macro-redefined` to the initialization option `clang.extraArgs`. See [[FAQ]] for details.

### Windows

If your project is compiled with MSVC, you may change the compiler driver (`%clang` above) to `clang-cl`, and use the initialization option `extraClangArguments` to pass three options:
`-fms-extensions -fms-compatibility -fdelayed-template-parsing`.

See https://clang.llvm.org/docs/MSVCCompatibility.html
