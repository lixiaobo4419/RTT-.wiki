Welcome to the RTT- wiki!
一、降内核
安装好Ubuntu后，下载4.13内核文件
sudo apt-get install linux-headers-4.13.0-45-generic linux-image-4.13.0-45-generic linux-image-extra-4.13.0-45-generic
命令行输入
grep menuentry /boot/grub/grub.cfg
查看可用的内核信息
修改Grub引导
sudo gedit /etc/default/grub
修改GRUB_DEFAULT=0为
GRUB_DEFAULT="gnulinux-advanced-xxxx>gnulinux-4.13.0-45-generic-advanced-xxxx"
其中xxxx为4.13的内核信息
保存退出，更新Grub引导
sudo update-grub
更新完成后重启系统
sudo reboot
由于未知的原因，reboot之后网卡不再工作，通过ifconfig命令可以查看到wlp4s0消失，需要断电重新给电，之后亦是如此

查看内核版本
name -r
发现已经降至4.13
