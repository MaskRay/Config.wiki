ffmpeg

```sh
git clone https://github.com/FFmpeg/FFmpeg
cd FFmpeg
mkdir -p out/release && cd out/release
../../configure --enable-shared --disable-x86asm
make -j $(nproc)
```
