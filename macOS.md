## System Settings

System Settings -> Customize modifier key -> Caps

defaults write -g InitialKeyRepeat -int 10
defaults write -g KeyRepeat -int 1

---

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/maskray/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

```zsh
brew install cmake neovim ninja
```

Use lldb:
```zsh
sudo DevToolsSecurity -enable
```

```zsh
asoftwareupdate -i 'Command Line Tools for Xcode-12.5'
sudo xcode-select --switch /Library/Developer/CommandLineTools/

softwareupdate --install-rosetta
```

LLVM
```zsh
/opt/homebrew/bin/cmake -GNinja -Sllvm -Bout/debug -DCMAKE_BUILD_TYPE=Debug -DCLANG_ENABLE_ARCMT=off -DCLANG_ENABLE_STATIC_ANALYZER=off -DCLANG_PLUGIN_SUPPORT=off -DLLVM_ENABLE_PROJECTS='clang;lld;compiler-rt' -DCOMPILER_RT_ENABLE_IOS=off -DLLVM_TARGETS_TO_BUILD='X86;AArch64' -DLLVM_ENABLE_UNWIND_TABLES=OFF -DLLVM_APPEND_VC_REV=OFF -DLLVM_OPTIMIZED_TABLEGEN=On
```

## Homebrew

```
bat
ccls
clang-format
cmake
eza
fd
fish
fzf
gh
ipython
koekeishiya/formulae/skhd
koekeishiya/formulae/yabai
lua
neovide
ninja
ripgrep
rust
tmux
zellij
```

## Terminal

Keyboard - Use Option as Meta

## iTerm2

Profiles-Keys:

* Left Option key: Esc+
* Right Option key: Esc+

## kanata

```
sudo '/Library/Application Support/org.pqrs/Karabiner-DriverKit-VirtualHIDDevice/Applications/Karabiner-VirtualHIDDevice-Daemon.app/Contents/MacOS/Karabiner-VirtualHIDDevice-Daemon'
sudo ~/Dev/kanata/target/release/kanata --cfg ~/.config/kanata/config.kbd
```
