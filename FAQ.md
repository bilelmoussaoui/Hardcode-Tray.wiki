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

### Who maintains the PPA of the patched version of `sni-qt`
[Stefan Ric](https://github.com/cybre), a guy from elementaryPlus 

### How to support an application in your theme
Open the application file in `database/applicationame`. 
If the corresponding icon line has more than one column, name the icon like the second column.
If not name it like the original icon.
Please follow [freedesktop.org standards](http://standards.freedesktop.org/icon-theme-spec/icon-theme-spec-latest.html)

### Why Google Chrome/Chromium extensions are not supported ? 
Sadly the user can't modify the content of the extensions folder, doing so mark the extension as corrupted.