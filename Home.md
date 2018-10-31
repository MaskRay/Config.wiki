```zsh
cd
git clone https://github.com/MaskRay/Config
cd Config
./deploy.bash
```

## Emacs

`sudo apt install libjansson-dev` => `--with-json` (default) => native `json-parse-string`

```zsh
mkdir -p ~/Dev/Emacs
cd ~/Dev/Emacs
git clone https://github.com/emacs-mirror/emacs
cd emacs
./autogen.sh
mkdir Release; cd Release
../configure --with-modules --with-xml2 CFLAGS='-O3 -march=native' LDFLAGS=-fuse-ld=lld
make -j
```

```zsh
git clone --branch=develop https://github.com/hlissner/doom-emacs ~/.emacs.d
```

## ccls

If you compile with local clang+llvm, `ninja clangFormat clangIndex clangTooling` should be sufficient.

```zsh
# link against local clang to leverage latest features
LLVM=$(realpath ~/llvm)
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_CXX_FLAGS=-gsplit-dwarf -DCMAKE_EXE_LINKER_FLAGS='-fuse-ld=lld' -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Release;$LLVM/Release/tools/clang;$LLVM;$LLVM/tools/clang"

# Debug build with local clang
LLVM=$(realpath ~/llvm)
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_CXX_FLAGS=-gsplit-dwarf -DCMAKE_EXE_LINKER_FLAGS='-fuse-ld=lld -Wl,--gdb-index' -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Release;$LLVM/Release/tools/clang;$LLVM;$LLVM/tools/clang"

# Debug build with local Debug clang
cmake -H. -BDebugClang -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_CXX_FLAGS=-gsplit-dwarf -DCMAKE_EXE_LINKER_FLAGS='-fuse-ld=lld -Wl,--gdb-index' -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Debug;$LLVM/Debug/tools/clang;$LLVM;$LLVM/tools/clang"

# Debug+ASAN build with local clang
LLVM=$(realpath ~/llvm)
cmake -H. -BASAN -G Ninja -DASAN=on -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=$LLVM/Release/bin/clang++ -DCMAKE_CXX_LINK_FLAGS=-fuse-ld=lld -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Release;$LLVM/Release/tools/clang;$LLVM;$LLVM/tools/clang"

# Debug build with bundled clang+llvm downloaded from releases.llvm.org
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_LINK_FLAGS='-fuse-ld=lld -Wl,-export-dynamic'
```

* Faster linking: `-gsplit-dwarf`, `-fuse-ld=lld`
* Function name in symbolizer: `-DCMAKE_CXX_LINK_FLAGS=-Wl,-export-dynamic`

## glibc

```zsh
mkdir Debug; cd Debug
../configure --prefix=/tmp/opt/glibc CFLAGS='-g3 -O2'
```

## Linux

```zsh
wget 'https://git.archlinux.org/svntogit/packages.git/plain/trunk/config?h=packages/linux' -O .config
yes '' | make config
bear make -j bzImage modules
```

## llvm

One build, for laptop:

```zsh
# laptop: -DLLVM_TARGETS_TO_BUILD=X86 ; for ccls
cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang -DBUILD_SHARED_LIBS=ON -DLLVM_ENABLE_LLD=ON -DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_GO_TESTS=OFF -DLLVM_INCLUDE_DOCS=OFF -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_OPTIMIZED_TABLEGEN=On -Brelease -H.
```

For workstation:

```zsh
# 0a) Collect profile and build -fprofile-instr-use= optimized clang
utils/collect_and_build_with_pgo.py --cmake-extra-arg LLVM_INCLUDE_GO_TESTS=OFF
ln -sT out/optimized Stable
# 0b)
cmake -H. -BStable -G Ninja -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_LLD=On

ninja -C Stable clang lld compiler-rt-headers asan msan profile ubsan

# workstation Release
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=~/llvm/Stable/bin/clang++ -DCMAKE_C_COMPILER=~/llvm/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_INCLUDE_GO_TESTS=OFF
# workstation Debug
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXE_LINKER_FLAGS=-Wl,--gdb-index -DCMAKE_SHARED_LINKER_FLAGS=-Wl,--gdb-index -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=~/llvm/Stable/bin/clang++ -DCMAKE_C_COMPILER=~/llvm/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_TABLEGEN=~/llvm/Stable/bin/llvm-tblgen -DLLVM_USE_SPLIT_DWARF=On -DCLANG_TABLEGEN=~/llvm/Stable/bin/clang-tblgen
# workstation Debug asan
cmake -H. -BASAN -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=~/llvm/Stable/bin/clang++ -DCMAKE_C_COMPILER=~/llvm/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_USE_SPLIT_DWARF=On -DLLVM_USE_SANITIZER=Address -DLLVM_INCLUDE_GO_TESTS=OFF -DLLVM_INCLUDE_DOCS=OFF -DLLVM_TABLEGEN=~/llvm/Stable/bin/llvm-tblgen -DLLVM_TARGETS_TO_BUILD=X86 -DCLANG_TABLEGEN=~/llvm/Stable/bin/clang-tblgen
# workstation Debug msan
cmake -H. -BMSAN -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=~/llvm/Stable/bin/clang++ -DCMAKE_C_COMPILER=~/llvm/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_USE_SPLIT_DWARF=On -DLLVM_USE_SANITIZER=Memory -DLLVM_INCLUDE_GO_TESTS=OFF -DLLVM_INCLUDE_DOCS=OFF -DLLVM_TABLEGEN=~/llvm/Stable/bin/llvm-tblgen -DLLVM_TARGETS_TO_BUILD=X86 -DCLANG_TABLEGEN=~/llvm/Stable/bin/clang-tblgen
```

* `-DBUILD_SHARED_LIBS` for building `libLLVM*.so` `libclang*.so` instead of `libLLVM*.a` `libclang*.a`
* `-DLLVM_ENABLE_LLD` for faster linking
* `-DLLVM_USE_SPLIT_DWARF` faster linking for `Debug` `RelWithDebInfo`. Don't use it in `Release` (`-gsplit-dwarf` implies `-gmlt` on Linux, which is wasteful if you don't need debug info)
* `-DLLVM_PARALLEL_LINK_JOBS=1` if memory is small
* `-Wl,--gdb-index` for speeding up gdb

## binutils-gdb

https://sourceware.org/git/?p=binutils-gdb.git;a=summary

`apt install bison flex texinfo`

binutils + ld + gas + gdb + gold
```
mkdir Debug; cd Debug
../configure --enable-binutils --enable-gas --enable-gdb --enable-gold --disable-gprof --enable-ld --enable-plugins --without-guile --prefix=~/.local/stow/gdb CFLAGS='-O0 -g' CXXFLAGS='-O0 -g'
bear make -j
```

## musl

```zsh
mkdir debug; cd debug
../configure --enable-optimize=no --enable-debug --prefix=~/.local/stow/musl CFLAGS=-fuse-ld=lld
# CFLAGS=-mlong-double-64 on powerpc64le
```

```
# ~/Dev/Bin/musl-gcc.specs
*cpp_options:
-nostdinc -isystem $HOME/musl/include -isystem $HOME/musl/arch/x86_64 -isystem $HOME/musl/arch/generic -isystem $HOME/musl/debug/obj/include -isystem include%s %(old_cpp_options)
```

### libc-test

```zsh
git clone git://repo.or.cz/libc-test.git
cd libc-test
```

```
# config.mak
CFLAGS += -specs ~/Dev/Bin/musl-gcc.specs
LDFLAGS += -specs ~/Dev/Bin/musl-gcc.specs

# config.mak.def minus glibc
```

## radare2

```zsh
## ASAN
CC=~/llvm/Stable/bin/clang CXX=~/llvm/Stable/bin/clang++ CFLAGS='-fsanitize=address,undefined -gsplit-dwarf' LDFLAGS='-fuse-ld=lld' meson . ASAN --buildtype=debug --prefix ~/.config/radare2/ASAN -Db_lundef=false
## Debug
CC=~/llvm/Stable/bin/clang CXX=~/llvm/Stable/bin/clang++ CFLAGS=-gsplit-dwarf LDFLAGS=-fuse-ld=lld meson . Debug --buildtype=debug --prefix ~/.config/radare2/Debug
## Release
CC=~/llvm/Stable/bin/clang CXX=~/llvm/Stable/bin/clang++ LDFLAGS=-fuse-ld=lld meson . Release --buildtype=release --prefix ~/.config/radare2/Release
```

```zsh
mkdir -p ~/.local/share/radare2
cd ~/.local/share/radare2
ln -s ~/Dev/Bin/radare2/libr/cons/d cons
ln -s ~/Dev/Bin/radare2/Release/libr/anal/d anal
ln -s ~/Dev/Bin/radare2/Release/libr/asm/d asm
ln -s ~/Dev/Bin/radare2/Release/libr/bin/d bin
ln -s ~/Dev/Bin/radare2/Release/libr/flag/d flag
ln -s ~/Dev/Bin/radare2/Release/libr/syscall/d syscall
```

radare2-regressions:

```zsh
export PKG_CONFIG_PATH=~/.config/radare2/Release/lib/x86_64-linux-gnu/pkgconfig
```

radare2-extras:

```
# R2_CFLAGS for r_asm.h
# R2PM_PREFIX for correct -Wl,-R
PKG_CONFIG_PATH=~/.local/lib/pkgconfig R2_CFLAGS=-I$HOME/.config/radare2/Release/include/libr R2PM_PREFIX=~/Dev/Bin/keystone/Release/llvm make -C keystone

cp Release/keystone.pc ~/.local/lib/pkgconfig/
# Edit libdir and includedir in keystone.pc

cd ~/.local/share/radare2/plugins
for i in ~/Dev/Bin/radare2-extras/keystone/*.so; do ln -s $i; done
```

keystone:

```zsh
cd ~/Dev/Bin
git clone https://github.com/keystone-engine/keystone
cd keystone
mkdir Release; cd Release
../make-lib.sh
# Modify Release/keystone.pc
# Release/llvm/lib/libkeystone.so
```

## wabt

```zsh
git clone https://github.com/WebAssembly/wabt

cmake -G Ninja -H. -Bout/clang/Release -DCMAKE_C_COMPILER=~/llvm/Stable/bin/clang -DCMAKE_CXX_COMPILER=~/llvm/Stable/bin/clang++ -DCMAKE_BUILD_TYPE=Release
cmake --build out/clang/Release
```
