### Clone Git Repository:
```
git clone -b "patches" https://github.com/HerbFargus/Atomic-Bomberman.git
```
### Dependencies:

```
sudo apt-get install mercurial automake libsdl1.2-dev libsdl-image1.2-dev libogg-dev libvorbis-dev libsigc++-1.2-dev
```

### Start Compiling:

```
./bootstrap
./configure --disable-libsigc
make 
make install
```

Latest wall:

`/usr/bin/ld: cannot find -lsigc`

Fix in `src/Makefile` with `-lsigc-2.0` but the ends up with undefined reference errors

FAILED BUILD LOG: http://pastebin.com/WXab5Eey

After a successful build:

Data error Logs:

http://pastebin.com/XpzpLeX5

### Install SDL_sound

from https://www.icculus.org/SDL_sound/

```
hg clone -r stable-1.0 http://hg.icculus.org/icculus/SDL_sound/
cd SDL_sound
./bootstrap
./configure --prefix=/usr/ --disable-smpeg --disable-mikmod 
  make
  make install
```

Now there is a libSDL_sound.a and libSDL_sound.la in your lib directory
and the file SDL_sound.h is in your SDL/ directory! If not - you used the
wrong flags witch configure! You can leave out make install and copy the
files into the directories yourself.


## MANUAL CONFIGS ALREADY DONE IN TESTING BRANCH

### Placating Automake

```
touch NEWS README AUTHORS ChangeLog
automake --add-missing
```

### Building

```
autoreconf -i
./configure 
make install
```

#### Patches:

Add header `#include <cstdlib>` to `filefinder.cpp` and `soundlist.cpp`

Fix classes in `render.h`

```
    Render();
    virtual ~Render();
```

### Install libsigc++:

http://ftp.gnome.org/pub/GNOME/sources/libsigc++/1.0/libsigc++-1.0.3.tar.gz

Copy sigc++ folder into directory `src`