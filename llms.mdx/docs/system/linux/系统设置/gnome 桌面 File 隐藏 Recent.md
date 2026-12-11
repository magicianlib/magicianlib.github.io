# gnome 桌面 File 隐藏 Recent (/docs/system/linux/%E7%B3%BB%E7%BB%9F%E8%AE%BE%E7%BD%AE/gnome%20%E6%A1%8C%E9%9D%A2%20File%20%E9%9A%90%E8%97%8F%20Recent)

先看下 gnome 默认 File 展示的侧边栏信息：

![gnome-desktop-default](https://@media/linux-media/SystemManager/GnomeDesktop/gnome-desktop-default.png)

这个侧边栏上的 Recent 我怎么看怎么烦，暴露我隐私不是？

干掉他！

```bash
$ gsettings set org.gnome.desktop.privacy remember-recent-files false
```

然后就好了：

![gnome-desktop-disable-recent](https://@media/linux-media/SystemManager/GnomeDesktop/gnome-desktop-disable-recent.png)