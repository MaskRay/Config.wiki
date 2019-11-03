```sh
apk add alpine-sdk clang cmake git lld
```

## llvm

```sh
apk add clang-dev  # emmintrin.h
apk add linux-headers python3-dev libedit-dev # needed by lldb
LLVM_COMMON=(-GNinja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DBUILD_SHARED_LIBS=On -DLLVM_APPEND_VC_REV=OFF -DLLVM_ENABLE_BINDINGS=OFF -DLLVM_ENABLE_LLD=On -DLLVM_ENABLE_PROJECTS='clang;clang-tools-extra;lldb;lld;compiler-rt;libcxx;libcxxabi' -DLLVM_TARGETS_TO_BUILD=X86)
```
