### How does the script work?
The script detects your current icon theme, and the right icon size for the indicator icons by detecting the current Desktop environment. The script reads the database file gets the correct theme icons and fixes your hardcoded icons.  

The only theme that covers almost every indicator that we support is Numix (right now), we suggest to give it a try.

### Why installing `python3-cairosvg` or `inkscape`
We use that to convert `svg` icons to `png` in case your theme has `svg` icons. You can use the script without installing any one of them but only `svg` icons will be fixed.


### Why using `sudo`
Almost all the application icons are stored in `/usr` or `/opt` that's why we need root permissions to modify those files.

### Why using `sudo -E` instead of `sudo`
We use `sudo -E` to preserve environment variables, to detect your Desktop environment. 

### Why installing a patched version of `sni-qt` 
Qt indicators are impossible to theme without using this patched version. As the icons are stored by default in `/tmp`, they are removed automatically whenever you close the application or restart the system. Using this patched version makes it possible by changing the icon path to `$HOME/.local/share/sni-qt/icons`

### Default theme is not correctly detected?
It's a known issue with XFCE and KDE. The default icon theme is stored by default on `org.gnome.desktop.interface icon-theme`. Some KDE/XFCE applications used to customize your desktop environment does not modify this value. You can either change it using `org.gnome.desktop.interface icon-theme "icon-theme"` or use  `--theme icon-theme` in order to force Hardcode-Tray to use an other icon theme, where "icon-theme" is the current icon theme you're using. 

### How to use git version?
In order to use Git version and be able to fix the latest supported application.

1 - Clone the repository
```bash
git clone https://github.com/bil-elmoussaoui/Hardcode-Tray
```
2 - Go to the cloned directory 
```bash
cd ./Hardcode-Tray
```
3 - Execute the script 
```bash
sudo -E python3 ./script.py
```
You can't run `hardcode-tray` as this will execute the latest stable version on your system. 

### Who maintains the PPA of the patched version of `sni-qt`
[Stefan Ric](https://github.com/cybre), a guy from elementaryPlus 

### How to support an application in your theme
Open the application file in `database/applicationame`. 
If the corresponding icon line has more than one column, name the icon like the second column.
If not name it like the original icon.
Please follow [freedesktop.org standards](http://standards.freedesktop.org/icon-theme-spec/icon-theme-spec-latest.html)

### Why Google Chrome/Chromium extensions are not supported ? 
Sadly the user can't modify the content of the extensions folder, doing so mark the extension as corrupted.