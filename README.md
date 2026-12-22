# Lofoten Dark Icons

This repository serves as a *complement* to the `Azure Glassy Dark Icons` repository by the author [L4ki](https://github.com/L4ki).

- `KDE store`: [https://store.kde.org/p/2154036/](https://store.kde.org/p/2154036)
- `Github`: [https://github.com/L4ki/Azure-Plasma-Themes/](https://github.com/L4ki/Azure-Plasma-Themes)

In addition, this project integrates the following projects:

- `places`: [Amy Dark Icons](https://store.kde.org/p/2011598)
- `mimetypes`: [TomoOS Kokoro Icons](https://github.com/UniCone-dev/Tomo-OS-Kokoro-Desktop)
- [Rowaita Icons](https://github.com/4e6anenk0/Rowaita-icon-theme)

> recursively search for files in a folder by file name:
> ```murex
> find <Path> -iname '*<Param-Str>*'
> find <Path> -type l -iname '*<Param-Str>*' # only search symlink
> find <Path> -type f -iname '*<Param-Str>*' # only search file
> find <Path> -type f,l -iname '*<Param-Str>*'
> ```

## Install

Copy this folder to `~/.local/share/icons`.

### Gnome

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
