```sh
dnf install autoconf automake cmake gcc-g++ gdb git tmux zsh
```

```sh
wget 'https://pubmirror2.math.uh.edu/fedora-buffet/fedora-secondary/releases/37/Server/s390x/iso/Fedora-Server-netinst-s390x-37-1.7.iso'
qemu-img create -f qcow2 fedora-s390x.qcow2 16G
sudo mount -o loop,ro Fedora-Server-dvd-s390x-27-1.6.iso /mnt
cp /mnt/images/kernel.img /mnt/images/initrd.img .
sudo umount /mnt
qemu-system-s390x -m 1G --nographic --device virtio-scsi \
  --drive file=Fedora-Server-dvd-s390x-37-1.7.iso,format=raw,if=none,id=c1 \
  --device scsi-cd,drive=c1 --hda fedora-s390x.qcow2 \
  --kernel kernel.img --initrd initrd.img
```
