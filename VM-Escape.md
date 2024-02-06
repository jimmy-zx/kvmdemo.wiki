# VM Escape

[Original paper](http://www.phrack.org/issues/70/5.html) [Github Source](https://github.com/mtalbi/vm_escape)

- CVE-2015-5165
- CVE-2015-7504

## Steps to reproduce

- Host: [Debian 8.11](https://cdimage.debian.org/mirror/cdimage/archive/8.11.1/)
- Guest: Debian 12.4 (any Linux guest should work)
- Emulator: [QEMU bd80b59](https://gitlab.com/qemu-project/qemu/-/tree/bd80b5963f58c601f31d3186b89887bf8e182fb5)
- Host kernel: [Linux 3.16](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/snapshot/linux-3.16.tar.gz)

### Guest preparation:

1. Install dependencies
```
apt-get install gdb build-essential
```

2. Clone and compile the exploit
```
make
```

### Host preparation:

1. Install dependencies
```bash
apt-get install gdb build-essential libgtk-3-dev qemu-kvm
apt-get build-dep qemu-system
```

3. Download QEMU and compile

```bash
mkdir build
cd build
../configure --target-list=x86_64-softmmu --enable-debug --disable-werror
make
```

3. Download Linux kernel and compile
```bash
cp /boor/config-`uname -r` .config
echo "CONFIG_ARCH_BINFMT_ELF_RANDOMIZE_PIE=y" >> .config
make olddefconfig
# make localmodconfig  # not portable!
echo "-vmescape" > localversion
make
make modules_install install
```

4. Upload the guest image to the host.

### Reproduce the exploit

1. Run the emulator

```bash
gdb --args <path to qemu> -enable-kvm -m 2048 -display vnc=:89 \
    -netdev user,id=t0, -device rtl8139,netdev=t0,id=nic0 \
    -netdev user,id=t1, -device pcnet,netdev=t1,id=nic1 \
    -drive file=<path_to_image>,format=qcow2,if=ide,cache=writeback
```

Inside gdb:
```
(gdb) set disable-randomization no
(gdb) r
```

You might want X11 to be installed on the host.

2. Inside guest, run `./vm-exploit`

### Troubleshooting

- The first run of `./vm-exploit` will most likely to fail.
- Repeat running `./vm-exploit` for 2-5 times. If the exploit still fails, restart qemu (not the VM)
- If the exploit results in a SEGFAULT, it is likely that the address of the exploited `struct IRQState` has different most-significant bits than the guest physical address of the payload (we can only control the least significant 4 bytes). Restart qemu.
