
Generating a bootable image may be seen as a 3-steps process:

1. Generate a chroot environment
2. Customize it
3. Build a bootable image

__debootstick__ takes care of step 3 only. As such, it follows the [UNIX philosophy](http://en.wikipedia.org/wiki/Unix_philosophy#Program_Design_in_the_UNIX_Environment): this limited scope makes it good at collaborating with other tools, such as __debootstrap__, __chroot__, or even __docker__.
