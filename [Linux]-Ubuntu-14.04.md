# 在Ubuntu 14.04 Server版安装桌面及远程连接

1. 安装xRDP及vncserver

```bash
    sudo apt-get install xrdp
    sudo apt-get install vnc4server tightvncserver
```

2. 安装Xfce桌面环境

```
    sudo apt-get install xubuntu-desktop
```
3. 设置xRDP

echo xfce4-session >~/.xsession
4. 设置配置文件

sudo gedit /etc/xrdp/startwm.sh
在. /etc/X11/Xsession 前一行插入

xfce4-session
5. 重启 xrdp

sudo service xrdp restart
6. 最后测试远程链接

7. 解決 tab 建自动补全的问题：

settings->window manager->keyboard，找到 supper+tab，移除快捷键即可

8. vs code

    make a backup first
    sudo sed -i 's/BIG-REQUESTS/_IG-REQUESTS/' /usr/lib/x86_64-linux-gnu/libxcb.so.1

9. google chrome

dpkg: dependency problems prevent configuration of google-chrome-stable:
 google-chrome-stable depends on libappindicator1; however:

sudo apt-get update
sudo apt-get install libgconf2-4 libnss3-1d libxss1
