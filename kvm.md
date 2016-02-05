
Repeatedly copying an image on a Flash drive can quickly destroy it. It is therefore advised to test the generated image before performing any copy on a real drive. kvm is a convenient tool for this.

# Simulating a copy of the image on a larger drive
In order to simulate a copy of the image on a larger drive, we copy the file and modify the size of this file copy.
```
$ cp img.dd img_on_drive; truncate -s 2G img_on_drive
```

# Running kvm
You can then test the image with kvm.
```
$ kvm -hda img_on_drive -m 1024
```

# Using kvm serial terminal
When working on a minimal OS (no graphical system), it is often convenient to disable the graphical window of kvm, and to use the emulated serial line of the virtual machine instead. The added value of this is that you can test the OS without leaving your current terminal.

In order to achieve this, we can use the following options of kvm:
```
-serial mon:stdio -nographic
```

You also need to let your OS know it should use its serial console. 
With systemd-based OSes, adding the kernel bootarg "console=ttyS0" is enough.
You can achieve this by editing the grub entry at bootup (select the entry and type 'e' when the grub screen appears).

Another option is to have this option in the generated image.
You can achieve this by adding the following option to your debootstick command line:
```
--config-kernel-bootargs console=ttyS0
```
(In this case, you may want to regenerate the final image without this option when you are done with kvm tests.)

Here is a sample test:
```
$ kvm -m 1024 -hda img_on_drive -serial mon:stdio -nographic
[...grub menu...]
[...possibly kernel messages...]
[...]

Ubuntu 14.04.1 LTS localhost ttyS0

localhost login: root
Welcome to Ubuntu 14.04.1 LTS ([...])
[...]

root@localhost:~# echo "We are inside the VM!"
We are inside the VM!
root@localhost:~# init 0
[...]
$  # back to your initial terminal
```

# Testing the UEFI boot
It is possible to test the UEFI boot by adding the following kvm option:
```
-bios /path/to/OVMF.fd
```

Recent operating systems provide this file at path `/usr/share/ovmf/OVMF.fd` if you install the package `ovmf`.

# Troubleshooting
The default amount of memory is 128Mb, which is very low for operating systems nowadays. If the system fails to boot for obscure reasons, try to increase this amount by using the `-m` option.