# Prerequisites
Clone the AviTab repository to somewhere, I'll call the directory _avitab_ in this guide. Clone recursively, i.e. passing `--recursive` to git.

## mupdf
* Clone the mupdf repository to an unrelated directory, I'll call it _mupdf_: `git clone --recursive git://git.ghostscript.com/mupdf.git`
* Copy _avitab_/mupdf-config.h to _mupdf_/include/mupdf/fitz/config.h
* Enter the mupdf repository and simply run `make`, it includes all of its dependencies and will build everything
* Run `sudo make install` to install the libraries and headers to /usr/local

## SDL2
* The standalone version requires libsdl2 to build and run. You don't need it if you only want the plugin.

## CMake files
I haven't added OS dependent tweaks to the CMake files yet, so you need to do some manual tweaking:
* remove the `install` command in _avitab_/src/CMakeLists.txt
* in the same file, also remove the three lines containing "static" in the upper part of the file
* in the same file, find the lines with -lSDLmain and replace it with simply `${SDL2_LIBRARIES}`. Note that SDL is only required to build the standalone version, the plugin does not require SDL.
* remove the next line about subsystem windows
* in _avitab_/src/gui_toolkit/CMakeLists.txt, add `pthread` to the linked libraries

# Compiling
* Create a directory called _build_ inside _avitab_
* Enter that directory and run `cmake ..`
* Now you should be able to compile by running `make AviTab-standalone`
* Copy the icons and chart directories from _avitab_ to _abitab_/build/src
* On success, you should be able to run the executable, located in _avitab_/build/src
