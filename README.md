# Azure Glassy Dark Icons

This repository serves as a *complement* to the `Azure Glassy Dark Icons` repository by the author [L4ki](https://github.com/L4ki).

## Azure Glassy Dark Icons

- `KDE store`: [https://store.kde.org/p/2154036/](https://store.kde.org/p/2154036)
- `Github`: [https://github.com/L4ki/Azure-Plasma-Themes/](https://github.com/L4ki/Azure-Plasma-Themes)

## KDE

> 按文件名递归搜索文件夹下的文件：
> ```murex
> find <Path> -iname '*<Param-Str>*'
> find <Path> -type l -iname '*<Param-Str>*' # 只搜索软链接
> find <Path> -type f -iname '*<Param-Str>*' # 只搜索文件
> ```

### system

复制`actions/48/`到目标位置后，建立链接：
```murex
out "$HOME/.local/share/icons/<Azure-Glassy-Dark-Icons>" -> set azure
ln -s ./system-lock-screen.svg "$azure/actions/48/system-lock-screen-symbolic.svg"
ln -s ./system-log-out.svg "$azure/actions/48/system-log-out-symbolic.svg"
ln -s ./system-reboot.svg "$azure/actions/48/system-reboot-symbolic.svg"
ln -s ./system-shutdown.svg "$azure/actions/48/system-shutdown-symbolic.svg"
ln -s ./system-suspend.svg "$azure/actions/48/system-suspend-symbolic.svg"
ln -s ./system-switch-user.svg "$azure/actions/48/system-switch-user-symbolic.svg"
```

然后从`actions`文件夹下删除原有的相关图标，包括非`symbolic`图标。

### trash

```murex
out "$HOME/.local/share/icons/<Azure-Glassy-Dark-Icons>" -> set azure
mv "$azure/places/64/user-trash.svg"
mv "$azure/places/64/backup-user-trash.svg"
mv "$azure/places/64/user-trash-full.svg"
mv "$azure/places/64/backup-user-trash-full.svg"
ln -s "$azure/places/24/user-trash.svg" "$azure/places/64/user-trash.svg"
ln -s "$azure/places/24/user-trash-full.svg" "$azure/places/64/user-trash-full.svg"
```

### remove native

1. `actions`: `notification-....svg`, `notifications-....svg`
2. `devices`: `input-keyboard-symbolic.svg`
3. `categories`: `applications-other-symbolic.svg`

## Gnome

```shell
ln -s ./systemsettings.svg ./org.gnome.Settings.svg
ln -s ./thunar-filemanager.svg ./org.gnome.Nautilus.svg
ln -s ./xterm.svg ./org.gnome.Terminal.svg
ln -s ./yast-sysconfig.svg ./org.gnome.tweaks.svg
ln -s ./utilities-system-monitor.svg ./org.gnome.SystemMonitor.svg
ln -s ./extensions.svg ./org.gnome.Shell.Extensions.svg
ln -s ./mail-client.svg ./evolution.svg
ln -s ./file-roller.svg ./org.gnome.FileRoller.svg
ln -s ./gedit.svg ./org.gnome.TextEditor.svg
ln -s ./font.svg ./org.gnome.font-viewer.svg
ln -s ./accessories-character-map.svg ./org.gnome.Characters.svg
ln -s ./protoncalendar.svg ./org.gnome.Calendar.svg
ln -s ./acroread.svg ./org.gnome.Evince.svg
ln -s ./clock.svg ./org.gnome.clocks.svg
ln -s ./gparted.svg ./org.gnome.baobab.svg
ln -s ./zoom.svg ./org.gnome.Totem.svg
ln -s ./imageviewer.svg ./org.gnome.Loupe.svg
ln -s ./kde-im-log-viewer.svg ./org.gnome.Logs.svg
ln -s ./multimedia-photo-manager.svg ./org.gnome.Snapshot.svg
ln -s ./password-manager.svg ./org.gnome.seahorse.Application.svg
```
