# Compiling Atomic Bomberman for Linux

## Dependencies

```
automake gcc libsdl1.2-dev libsdl-mixer1.2-dev libsdl-image1.2-dev libsigc++-1.2-dev
```

sldsound:

```
wget http://icculus.org/SDL_sound/downloads/SDL_sound-1.0.1.tar.gz | tar -zxvf SDL_sound-1.0.1.tar.gz
cd SDL_sound-1.0.1
./configure
make
sudo make install
```

PATCHES:

copy or symlink all SDL files from `/usr/include/SDL` to `/usr/local/include/SDL`

Add header `#include <cstdlib>` to `filefinder.cpp` and `soundlist.cpp`

Fix classes in render.h

```
    Render();
    virtual ~Render();
```

copy 
## Build Makefiles:

autoreconf -i

./configure
make
install



