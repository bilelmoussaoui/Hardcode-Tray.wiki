The script detects your current theme, and the right icon size for the indicator icons by detecting the current Desktop environment. The script will read the database file and get the right symbolic icons and fix all your hardcoded icons.  

The only theme that covers almost every indicator theme that we support is Numix, we suggest you to give it a try.

### Why installing `python3-cairosvg` 
We use that to convert `svg` icons to `png` in case your theme has `svg` icons.

### Why using `sudo`
Almost all the applications icons are stored in `/usr` or `/opt` that's why we need root permissions to modify those files.

### Why using `sudo -E` instead of `sudo`
We use `sudo -E` to preserve environment variables, which means to make it possible for us to detect your Desktop environment. 

### Why installing a patched version of `sni-qt` 
Qt indicators are impossible to theme without using this patched version. As the icons are stored by default in `/tmp` the icons are removed automatically whenever you close the application/restart the system. Using this patched version make it possible by changing the path to `$HOME/.local/share/sni-qt/icons`

### Who maintains the PPA of the patched version of `sni-qt`
[Stefan Ric](https://github.com/cybre), a guy from elementaryPlus 