### 烧录U盘
 1. 选择国内镜像 [下载官方DVD](http://mirrors.aliyun.com/debian-cd/8.1.0/amd64/iso-dvd/debian-8.1.0-amd64-DVD-1.iso) 。
 1. 插入U盘，将DVD写入到硬盘映像。如图：

 ![将官方安装光盘烧至U盘](https://static.oschina.net/uploads/img/201509/04232415_meq2.png "用Ultra烧制U盘")


### 修改配置文件
 1. 需要修改的文件列表

 ![文件列表](https://static.oschina.net/uploads/img/201509/04233321_ZG3H.png "需要修改的文件列表")
 1. 光盘根目录新增preseed自动安装脚本 _[debian8.ks](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/debian8.ks)_ （后缀ks是kickstart的简称）。
 1. _[syslinux.cfg](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/syslinux-usb.cfg)_ 是U盘引导的主入口。
```
path 
include menu.cfg
default vesamenu.c32
# 1 = 自动确认，无需手敲回车
prompt 1
timeout 5
```
- _[isolinux.cfg](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/syslinux-usb.cfg)_ 是 ISO、光盘 引导的主入口。
- _menu.cfg_ 在 _[syslinux.cfg](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/syslinux-usb.cfg)_ 被 include ，按需修改。
- _[splash.png](https://static.oschina.net/uploads/img/201509/04235136_gBPC.png)_ 是启动画面，按需修改。
- _[txt.cfg](https://www.debian.org/releases/stable/i386/apbs02.html.en)_ 在 menu.cfg 被 include ，添加 auto 和 file 参数。
```
# 引导系统是DVD里自带的，默认会把光盘挂载到 /cdrom 目录下、系统安装到 /target 目录里。
default install-auto
label install-auto
	menu label ^Auto Install with text
	kernel /install.amd/vmlinuz
	append vga=788 initrd=/install.amd/initrd.gz auto=true file=/cdrom/debian8.ks --- quiet 
# 安装过程中可使用的快捷键
Ctrl + Alt + F1 # 文本安装界面（默认）
Ctrl + Alt + F2 # 可激活终端
Ctrl + Alt + F4 # 安装日志 /var/log/syslog
```
- _[gtk.cfg](https://www.debian.org/releases/stable/amd64/ch05s03.html.en)_ 在 _[syslinux.cfg](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/syslinux-usb.cfg)_ 被 include ，使用 gui 方式安装。
```
# 可能有用的调试参数 BOOT_DEBUG=1 DEBCONF_DEBUG=5 DEBCONF_PRIORITY=low showopts persistent noprompt
label installgui-auto
	menu default
	menu label ^Auto Install on Graphical
	kernel /install.amd/vmlinuz
	append vga=788 initrd=/install.amd/gtk/initrd.gz auto=true file=/cdrom/debian8.ks --- quiet 
# 相比文本安装，激活了F5
Ctrl + Alt + F5 # GUI安装界面（默认）， 此时 F1 不能用了。
```
 1. _tools_ 目录里放一些自己的工具或软件包
```
# 可在安装结束后拷入系统，比如：
d-i  preseed/late_command       string cp -frv /cdrom/tools/* /target/opt/
```
### 批量生产和享受吧
- 基本每次只需要修改 _[debian8.ks](https://github.com/higkoo/linux-tunning-config/blob/master/kickstart/debian8.ks)_ 即可定制系统了。
![引导页面](https://static.oschina.net/uploads/img/201509/05002046_CIt1.png "引导效果示意图")