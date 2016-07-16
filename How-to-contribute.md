##Easiest way: Report an issue
You see an unthemed icon in your tray? Just open an issue report and let us know which app causes problems

##If you know how to code and use github: Create a pull-request
### First step: Modify the database file
We use a `csv` database file that contains: The application name, the application database file, the application path, and the sni-qt prefix
* The application name; is shown to the user whenever an icon is modified 
* The application database file; contains the icon names and the symbolic link names.
* The application path; for normal hardcoded applications this must be the path to the hardcoded icons. If it's a Qt application this can be a file/folder to verify that the application is installed
* Sni-qt Prefix; See [Qt Applications](https://github.com/bil-elmoussaoui/Hardcode-Tray/wiki/How-to-contribute#second-step-create-the-application-database-file)

### Second step: Create the application database file 
<p style="text-align: justify;">The database file must have the same name as the one added in the script database file. This file has the format of a csv file but does not have any extensions to avoid bad looking in Github since we don't respect line/columns numbers in some files.</p>

**1. Normal hardcoded applications**<br>
<p style="text-align: justify;">For this type of hardcoded applications, the file has to contain two columns. The icon name in the hardcoded path, and the symbolic icon name. The symbolic icon name does not need to have the extension. Example : `available_19.png, hangouts-available`</p>

**2. Qt applications** <br>
- _How do Qt indicators works?_ <br>
<p style="text-align: justify;">Qt applications use the `/tmp` folder to store the icons, and the icons are automatically removed once the application is closed. This makes changing those icons impossible as the folders have a different name whenever you restart the application. That's why we use the patched version of `sni-qt`, this patched version allows us to store the icons that are in `/tmp` in `$HOME/.local/share/sni-qt/icons`.</p>
- _What should I add to the database file?_<br>
<p style="text-align: justify;">Each application folder in `/tmp` has a name like `sni-qt_x-y-z` the y,z changes whenever you restart the application, the x is the folder name that we need to create in `$HOME/.local/share/sni-qt/icons`. Inside this folder `/tmp/sni-qt_x-y-z/icons/hicolor/24x24/apps` you will find the icons. Each icon has a name like `x-w-icon_name.png` the x is the same as in the folder name, the w changes whenever the application restarts and the icon_name is the icon that you should add in `$HOME/.local/share/icons/x/icon_name.png`
If the database file has a different name than `x`, the Sni-Qt prefix should have x as a value. Otherwise, you can keep it empty. </p>
PS: you can only use png icons.<br>
<p style="text-align: justify;">The database file in this case must contain: the icon name, the symbolic icon name, and the Qt script name. The qt script name is stored in `/database/scripts/` and used to convert svg icons to png and copy them to the right folder name in `$HOME/.local/share/sni-qt/icons/`.Example : `a7645681bdc53a4f4e8080546ccbb93d.png, bitcoin-indicator, qt-tray`</p>

**3. Electron applications**<br> 
Electron based applications often store their data on `app.asar` file that can be found on the installation path of the application. `.asar` are like zip files, created to store modules, images and whatever an application might need in order to work correctly on all the platforms.
To extract the file, you will need to install `asar` : <br/>
<pre>sudo npm -g install asar</pre>
After that, extract the archive file (More informations can be found [here](https://www.npmjs.com/package/asar))<br/>
<pre>asar extract app.asar</pre>
Once the file is extracted, the first step is to look for the tray icons used by the application by default. Once you've found the icon names, the next step will be getting the icons key from the header file.
For that, you will need to get the header information from the `asar` file. To do so, all you have to do is using this python script 
```python
import struct
import json
from functools import reduce

filename = "app.asar"

asarfile = open(filename, 'rb')
asarfile.seek(4)

len1 = struct.unpack('I', asarfile.read(4))[0]
len2 = struct.unpack('I', asarfile.read(4))[0]
len3 = struct.unpack('I', asarfile.read(4))[0]
header_size = len3
zeros_padding = (len2-4-len3)

header = asarfile.read(header_size).decode('utf-8')

files = json.loads(header)
with open("header.json", 'w') as fp:
    json.dump(files, fp, sort_keys=True, indent=4)
```
The hardest part is to read the `JSON` file and find out the keys of each icon.
 
You can also extract the content of the `.asar` file using `asar` npm package. You can install it using `sudo npm install -g asar` and use `asar extract app.asar ./destfolder` to extract the content of the file to the destination folder.

Once you've finished that, the latest part is to create a database file for your application with <br/>
`files/images/files/stremio-small.png, stremio-tray, electron, app.asar`<br/>
All you've to change are the first and second column. The first column with the full path to the icon with JSON keys and the second with the new icon name.

**4.  Special application**<br>
Some applications like Spotify, Google Chrome or Chromium have icons hardcoded in a zip folder or a binary file. You can fix those icons by creating a script that will handle the pack, copy, unpack part. You can take a look at Spotify script to have an idea how that works.
The database file in this case must contain the icon name, the symbolic icon name, the script name, and the zip/binary file.
For example : `spotify-linux-512.png, spotify-indicator, spotify, resources.zip`

### Last step: Create a pull request
If you don't know how to use git, you can open a new issue with the right information as mentioned in the first and the second step and we will do the rest for you.