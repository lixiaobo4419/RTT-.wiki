一、降内核
主要参考如下两个链接进行降内核版本的操作
https://www.cnblogs.com/smartjourneys/p/9129886.html
https://blog.csdn.net/andyL_05/article/details/89877063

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

二.刷写固件
参考如下链接教程进行刷写
https://github.com/HappyZ/iw_intel8260_localization/wiki/Enable-802.11mc-FTM-on-Intel-8260

1.iwlwifi Installation
Prepare
cd /lib/firmware
如下下载需要较长时间
sudo wget https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/linux-firmware.git/tree/iwlwifi-8000C-31.ucode
sudo apt install mokutil
密码可设置为00000000
sudo mokutil --disable-validation
查看文件夹目录，删除iwlwifi-8000C-*.ucode，其中*>31

Install
git clone https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/backport-iwlwifi.git -b release/LinuxCore30
cd backport-iwlwifi
make defconfig-iwlwifi-public
sed -i 's/CPTCFG_IWLMVM_VENDOR_CMDS=y/# CPTCFG_IWLMVM_VENDOR_CMDS is not set/' .config
在make之前，需要修改一些代码,打开如下文件
sudo gedit net/wireless/nl80211.c
定位函数nl80211_start_ap，将其最后几行修改为
 static int nl80211_start_ap(struct sk_buff *skb, struct genl_info *info)
 {
...
 	kfree(params.acl);

+	nl80211_start_ftm_responder(skb, info);
+
 	return err;
 }
同时将整个static int nl80211_start_ftm_responder函数移动到nl80211_start_ap上面
之后，打开如下函数
sudo gedit drivers/net/wireless/intel/iwlwifi/mvm/constants.h
将#define IWL_MVM_TOF_IS_RESPONDER的值改为1
然后就可以make&install了
make -j4
_sudo make install_