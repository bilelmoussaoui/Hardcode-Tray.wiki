The script detects your current icon theme, and the right icon size for the indicator icons by detecting the current Desktop environment. The script reads the database file and gets the right symbolic icons and fixes all your hardcoded icons.  

The only theme that covers almost every indicator that we support is Numix (right now), we suggest to give it a try.

### Why installing `python3-cairosvg` 
We use that to convert `svg` icons to `png` in case your theme has `svg` icons.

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
If the application does have a symbolic icon name. Which means that you will only find more than one column per line, you should add the icons in the application path that you will find in `db.csv` with the symbolic icon name to your theme. The symbolic icons names are always in the second column in the database file.
If not, your icons must have the same icon name as the icons names.
Please follow [freedesktop.org standards](http://standards.freedesktop.org/icon-theme-spec/icon-theme-spec-latest.html)