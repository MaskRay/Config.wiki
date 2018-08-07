```zsh
cd
git clone https://github.com/MaskRay/Config
cd Config
./deploy.bash
```

## Emacs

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

```zsh
# link against local clang to leverage latest features
LLVM=$(realpath ~/llvm)
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_CXX_FLAGS=-gsplit-dwarf -DCMAKE_EXE_LINKER_FLAGS='-fuse-ld=lld' -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Release;$LLVM/Release/tools/clang;$LLVM;$LLVM/tools/clang"

# Debug build with bundled clang+llvm downloaded from releases.llvm.org
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_LINK_FLAGS='-fuse-ld=lld -Wl,-export-dynamic' -DCMAKE_EXPORT_COMPILE_COMMANDS=On

# Debug build with local clang
LLVM=$(realpath ~/llvm)
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_CXX_FLAGS=-gsplit-dwarf -DCMAKE_EXE_LINKER_FLAGS='-fuse-ld=lld -Wl,--gdb-index' -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$LLVM/Release;$LLVM/Release/tools/clang;$LLVM;$LLVM/tools/clang"
```

* Faster linking: `-gsplit-dwarf`, `-fuse-ld=lld`
* Function name in symbolizer: `-DCMAKE_CXX_LINK_FLAGS=-Wl,-export-dynamic`

## llvm

```zsh
# laptop: -DLLVM_TARGETS_TO_BUILD=X86 ; for ccls
cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DBUILD_SHARED_LIBS=ON -DLLVM_ENABLE_LLD=ON -DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_GO_TESTS=OFF -DLLVM_INCLUDE_DOCS=OFF -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_USE_SPLIT_DWARF=On -DLLVM_OPTIMIZED_TABLEGEN=On -Brelease -H.
# workstation Stable
cmake -H. -BStable -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=clang++-4.0 -DCMAKE_C_COMPILER=clang-4.0 -DLLVM_ENABLE_LLD=On
ninja -C Stable clang lld
# workstation Release
LLVM=$(realpath ~/llvm)
cmake -H. -BRelease -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_C_COMPILER=$LLVM/Stable/bin/clang -DLLVM_ENABLE_LLD=On -DBUILD_SHARED_LIBS=On
# workstation Debug
LLVM=$(realpath ~/llvm)
cmake -H. -BDebug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXE_LINKER_FLAGS=-Wl,--gdb-index -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_C_COMPILER=$LLVM/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_USE_SPLIT_DWARF=On -DLLVM_OPTIMIZED_TABLEGEN=On
# workstation Debug Memory
cmake -H. -BMSAN -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DCMAKE_CXX_COMPILER=$LLVM/Stable/bin/clang++ -DCMAKE_C_COMPILER=$LLVM/Stable/bin/clang -DBUILD_SHARED_LIBS=On -DLLVM_ENABLE_LLD=On -DLLVM_USE_SPLIT_DWARF=On -DLLVM_OPTIMIZED_TABLEGEN=On -DLLVM_USE_SANITIZER=Memory -DLLVM_INCLUDE_GO_TESTS=OFF -DLLVM_INCLUDE_DOCS=OFF -DLLVM_TARGETS_TO_BUILD=X86
```

## musl

```zsh
mkdir debug; cd debug
../configure --enable-optimize=no --enable-debug --prefix=~/.local/stow/musl
```

## radare2

```zsh
## asan
LLVM=$(realpath ~/llvm)
CC=$LLVM/Stable/bin/clang CXX=$LLVM/Stable/bin/clang++ CFLAGS='-fsanitize=address,undefined -gsplit-dwarf' LDFLAGS='-fuse-ld=lld' meson . asan --buildtype=debug --prefix ~/.config/radare2/asan -Db_lundef=false
## debug
CC=$LLVM/Stable/bin/clang CXX=$LLVM/Stable/bin/clang++ CFLAGS=-gsplit-dwarf LDFLAGS=-fuse-ld=lld meson . debug --buildtype=debug --prefix ~/.config/radare2/debug
## release
CC=$LLVM/Stable/bin/clang CXX=$LLVM/Stable/bin/clang++ LDFLAGS=-fuse-ld=lld meson . release --buildtype=release --prefix ~/.config/radare2/release
```

```zsh
mkdir -p ~/.local/share/radare2
cd ~/.local/share/radare2
ln -s ~/Dev/Bin/radare2/libr/cons/d cons
ln -s ~/Dev/Bin/radare2/release/libr/anal/d anal
ln -s ~/Dev/Bin/radare2/release/libr/asm/d asm
ln -s ~/Dev/Bin/radare2/release/libr/bin/d bin
ln -s ~/Dev/Bin/radare2/release/libr/flag/d flag
ln -s ~/Dev/Bin/radare2/release/libr/syscall/d syscall
```

radare2-regressions:

```zsh
export PKG_CONFIG_PATH=~/.config/radare2/release/lib/x86_64-linux-gnu/pkgconfig
```
