## Install Quake source port
   
   There are very (very) many source ports to choose from. Pick whichever you like. If you have no preference you can try:

- `sudo apt install quakespasm`
- https://github.com/andrei-drexler/ironwail

**Note for macOS: You may want to use [vkQuake](http://www.macsourceports.com/game/quake).**


## Install Trenchbroom
- Cop from the [releases](https://github.com/TrenchBroom/TrenchBroom/releases) page on GitHub or the [Flatpak](https://flathub.org/apps/com.kristianduske.TrenchBroom). **Note: sometimes Flatpaks will fuck you over with paths and filesystem access so maybe don't use the Flatpak unless you have to.**

**Note for macOS: TrenchBroom has a macOS build, it should work on an M1, but please report your experiences.**

## Install map compilation tools

- Think of Trenchbroom like your code editor and ericw-tools as your compiler.
- Clone [ericw-tools](https://github.com/ericwa/ericw-tools)

**Note for macOS: These also have a macOS build but again, please share your experience.**

## Obtain Quake game files

[piracy is a serious crime](https://archive.org/details/quake_dos)

Your source port will expect your ill-gotten gains to be in a particular directory and will automatically load them on startup. If it can't find it every source port should have a command-line parameter to specify the directory of your WADs.

## Download Quake Textures

In addition to the original Quake game files, you will need textures which can be found [here](https://www.quaddicted.com/files/wads/base.zip). **You will need these later to get map textures working in TrenchBroom.** You can play this file anywhere, but for convenience you might as well place it in your Quake game files directory.
