
You can use debootstrap to generate a chroot environment. 

For example, in order to generate a chroot environment based on Debian 8 (Jessie): 
```
debootstrap --arch=amd64 --variant=minbase jessie fs http://ftp.debian.org/debian/
```

debootstick will need to install a set of additionnal packages in the image. If you want to speed up debootstick operation, you can include them when running debootstrap, by adding the following option to the above command: `--include=linux-image-amd64,gdisk,grub-pc,lvm2`. 

Of course you can also add any other package you wish.

**Issue with Ubuntu 12.04 (Precise)**: In this OS version the package `gdisk`, which debootstick needs to have in the chroot environment, is available in the **universe** component. Therefore, when running debootstrap to generate a Precise-based environment, you must add this option: `--components=main,universe`.
