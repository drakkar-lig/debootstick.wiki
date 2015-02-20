
The most simple way of generating a bootable image using debootstick is to follow the following steps.

1. Generate a chroot environment:
 ```
 $ debootstrap --arch=amd64 --variant=minbase trusty /tmp/trusty_tree
 ```
 
2. Customize it:
 ```
 $ chroot /tmp/trusty_tree
 $ passwd       # update root password
 $ [...]        # other customizations
 $ exit         # exit from chroot
 ```
 
3. Generate the bootable image:
 ```
 $ debootstick /tmp/trusty_tree /tmp/img.dd
 ```
 
4. Test it with kvm.
 ```
 $ cp /tmp/img.dd /tmp/img.dd-test  # let's work on a copy, our test is destructive
 $ truncate -s 2G /tmp/img.dd-test  # simulate a copy on a 2G-large USB stick
 $ kvm -hda /tmp/img.dd-test        # the test itself
 ```
 
5. Copy the boot image to a USB stick or disk.
 ```
 $ dd bs=10M if=/tmp/img.dd of=/dev/your-device
 ```
