# Realme-GT2-Pro-bootloader-unlock
真我gt2pro解锁bl


首先感谢所有前人栽树和思路。强解bl教程。
注明：此教程贴非我原创，我只是整合了大家的思路和文件并实施。

其他欧加系的骁龙8 cpu同理。我基于真我gt2pro。
原理：临时root替换abl和ocdt分区，解锁bl，刷回本机备份。

首先我利用的是很老的dirtypipe，需要降级到12。
执行漏洞脚本会得到10848端口的telnet的root。
有其他的漏洞root也行，反正就是拿到临时root。

首先，一定要打开oem解锁，忘了必砖。

登进去执行备份，备份一定要做，然后备份镜像放到自己电脑上：
（如果忘了备份可以用我提供的镜像恢复）
dd if=/dev/block/by-name/abl_a of=/sdcard/abl_a_backup.img && dd if=/dev/block/by-name/abl_b of=/sdcard/abl_b_backup.img && dd if=/dev/block/by-name/ocdt of=/sdcard/ocdt_backup.img

然后使用一加10pro的abl和ocdt镜像刷入：
dd if=/sdcard/abl.img of=/dev/block/by-name/abl_a && dd if=/sdcard/abl.img of=/dev/block/by-name/abl_b && dd if=/sdcard/ocdt.img of=/dev/block/by-name/ocdt

adb reboot bootloader
fastboot flashing unlock
执行解锁，会重启开机，不能触摸是正常现象。
长按按键重启，进到bootloader
fastboot reboot fastboot
在fastbootd刷入备份的本机文件
fastboot flash abl abl.img
fastboot flash ocdt ocdt.img
重启手机，你就完美解锁bl
