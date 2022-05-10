This page is currently in progress and in most cases will probably not work. It is a place for me to collect my thoughts and take notes on steps I am taking to achieve certain goals.

### Building to Web
- Build novalib.a using ```makefile``` located in nova2d/nova-zero/src/makefile. 
    - make
    - make library
- Box2d.a is already built and located in nova2d/box2d/box2d.a
- Make sure all your resources/assets/images/sounds are located in a 'res' folder inside the same folder as the makefile you create in the next step
- Inside your project create a makefile similar to the one below:

```
CPP := em++ -std=c++14
CPPFLAGS := --emrun -DNOVA_EMSCRIPTEN ..\..\box2d\box2d.a ..\..\nova-zero\src\novalib.a -O2 -s USE_WEBGL2=1 -s USE_SDL=2 -s USE_SDL_TTF=2 -s USE_SDL_IMAGE=2 -s SDL2_IMAGE_FORMATS='["png"]' -s SDL2_MIXER_FORMATS=[ogg,mp3] -s USE_SDL_MIXER=2 -s USE_OGG=1 -s USE_VORBIS=1 -s USE_MPG123=1 -s USE_MODPLUG=1 --preload-file res

I1 = -I..\..\box2d
I2 = -I..\..\nova-zero\src

SRCS := $(wildcard *.cpp) $(wildcard scenes/*.cpp)

all: 
	$(CPP) $(CPPFLAGS) $(I1) $(I2) $(SRCS) -o index.html
```

Test by running "emrun .\index.html" or loading to webpage.

If building to web fails with unknown module "requests" try:
```C:\path-to-emsdk-python.exe -m pip install request```