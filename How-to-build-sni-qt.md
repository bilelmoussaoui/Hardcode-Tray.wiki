If you're not using a Debian based distro, the best way to install the patched version of sni-qt is by building it from source code.

## Dependencies
* `cmake`
* `gcc`
     - 32 bits
          - `gcc-multilib` package in Arch
* `qt4-default` 
     - 64 bits
          - `qt-devel` package in Fedora
     - 32 bits
          - `lib32-qt4` package in Arch
* `dbusmenu-qt` <br />
     - 64 bits
          - `libdbusmenu-qt-dev` package in Ubuntu
          - `dbusmenu-qt-devel` package in Fedora 
          - `libdbusmenu-qt4` package in Arch
          - `libdbusmenu-qt` package with flag `qt4` in Gentoo
     - 32 bits
          - `lib32-libdbusmenu-qt` package in Arch


## How to build
1. Install `bzr` 
2. Clone the branch <br/>
     `bzr branch lp:~cybre/elementary+/sni-qt-patched`
3. Use terminal to go the cloned directory  <br/>
     `cd ./sni-qt-patched`
4. Load the patch  <br/>
     `patch -p1 -i debian/patches/custom-icons-injection`
5. Create a `build` folder using  <br/>
     `mkdir build && cd ./build`
6. Type in your terminal  <br/>
     `cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release ../`
7. And afterwards  <br/>
     `make`
8. `sudo make install`

In order to compile a 32 bits version of `sni-qt` you will need to install a 32 bits version of the dependencies.

1. Clone the branch in a new folder <br>
`bzr branch lp:~cybre/elementary+/sni-qt-patched`
2. Load the patch  <br>
`cd sni-qt-patched && patch -p1 -i debian/patches/custom-icons-injection`
3. Create a `build` folder using <br>
 `mkdir build && cd ./build`
4. Execute those commands one after an other to compile a 32 bits version of the code
     <pre>
     export CC="gcc -m32"
     export CXX="g++ -m32"
     export PKG_CONFIG_PATH=/usr/lib32/pkgconfig
     export CFLAGS="$(pkg-config --cflags QtCore) ${CFLAGS}"
     export CXXFLAGS="$(pkg-config --cflags QtCore) ${CXXFLAGS}"
     </pre>
5. Type in your terminal  <br>
<pre>cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DQT_PLUGINS_DIR=/usr/lib32/qt/plugins ../</pre> 
6. `make && sudo make install`


And voilá! You've built and installed the patched version of sni-qt, if you've any issue with that you can open a new issue [here](https://github.com/bil-elmoussaoui/Hardcode-Tray/issues).