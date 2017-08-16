> 华硕官方梅林固件相比改版koolshare固件少了一些设置，本文介绍一些实用的功能

# 单线多拨

之前一篇文章介绍了通过IPTV+网线串联的方式实现双拨，详情见这里：


使用改版koolshare固件，无需设置IPTV和串联网线，只需要在双拨的设置页面里勾选Multiple PPPd support选项即可：

图片

# 查看当前无线发射功率

无需使用telnet工具就可以查看当前无线发射功率，如下图所示，在Tools->Run Cmd里面输入如下指令即可：

    wl txpwr_target_max

图片



参考：

* [【RT-AC68U】【RT-AC66UB1】【20170610】380.66_4-X7.5 固件发布](http://koolshare.cn/forum.php?mod=viewthread&tid=110391&extra=page%3D1%26filter%3Dtypeid%26typeid%3D68)
* [RT-AC68U_X7.5固件下载地址](http://firmware.koolshare.cn/merlin_8wan_firmware/RT-AC66U_B1/X7.5/)