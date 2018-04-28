Welcome to the Config wiki!

## radare2

```zsh
## asan
CC=clang CXX=clang++ LDFLAGS='-fuse-ld=lld -lasan' meson . asan --buildtype=debug -Db_sanitize=address --prefix ~/.config/radare2/asan
## debug
CC=clang CXX=clang++ LDFLAGS=-fuse-ld=lld meson . debug --buildtype=debug --prefix ~/.config/radare2/debug
## release
CC=clang CXX=clang++ LDFLAGS=-fuse-ld=lld meson . release --buildtype=release --prefix ~/.config/radare2/release
```