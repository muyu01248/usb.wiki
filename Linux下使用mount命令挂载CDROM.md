Linux下使用mount命令挂载CDROM

    博客分类： linux 

LinuxCentOSCSSFlashBash 

Linux显示所有的目录都在一个目录树下，而于他们位于哪一个驱动器/硬件无关。
在Linux下的磁盘内容作为子目录形式出现的。可移动介质的内容不会自动出现在这些自目录的，
我们必须通过挂载驱动器来实现。


用mount命令来挂载cdrom.

命令：
mount -t auto /dev/cdrom /mnt/cdrom