As any Linux and Unix software, you must build and then install the produced programs from sources. The build process its take sources and produce the programs by hand, for Moonlight desktop environment its recommended try to search if there a ready to use package made for your distribution.

## Requirements and Dependencies
1. GCC 4.6 (*) or superior
2. CMake 2.8 or superior
3. Qt 5.2 or superior
3. [libqtxdg](https://github.com/lxde/libqtxdg) for Qt5
4. [liblxqt](https://github.com/lxde/liblxqt) for Qt5

Due makes use of C++11 features, the GCC and QT5, any version of OS distribution since 2016 have it, for olders you must use backported packages or try to find a ready to use packages for your linux, either must be build/backported and install by yourself.

## Build process

All the desktop unless others, have a base in C++ Micro Services, event usage of Dbus. In this way the comunication with each desktop component are fast taking in consideration the QT5 heaviweight.

### **1** Build CppMicroServices library

Moonlight use a modified version of The C++ Micro Services library, version series 2.X (today C++ Micro services are in 3.X), provides a dynamic service registry and module system, partially based the OSGi Core Release 5 specifications, and a gcc with C++11 features its mandatory:

  1. Download the sources: `git clone https://github.com/MoonLightDE/CppMicroServices.git`
  2. Create a folder to compile: `mkdir build;cd build`
  3. Configure the building of LibC++MicroServices: `cmake .. -DLIBRARY_INSTALL_DIR=/usr/local/lib`
  4. Build: `make`
  5. Install: `sudo make install`

If you wish this library documentation to be generated before install, you must have installed `doxygen`, the generated documentation will be at: `/usr/local/share/CppMicroServices/doc/`.

### **2** Build Moonlight core

The core Moonlight software produced the start point to use the desktop, and coordinates the communication between modules and the CppMicroServices have the registration of that modules

   1. Download the sources: `git clone https://github.com/MoonLightDE/MoonLightDE.git`
   2. Create a "build" folder inside the folder containing the sources: `mkdir build; cd build`.
   3. Configure it, the CppMicroServices library must be preinstalled: `cmake ..`
   4. Build: `make`
   5. Install: `make install`
   6. Now the moonligth-core program are installed to lauch

### **3** Complementary software

Moonlight Desktop are based and inspired in the pre LXQt, the RazorQT desktop and the simplicity of LXDE, so when get fissioned many modules comes usefully to MoonlightDE.
So event reinventing the well, lest get reuse it:

3. Lxqt-session (see the lxqt build instructions)
4. Lxqt-common (see the lxqt build instructions)

To execute moonlight write the command: `moonlightDEcore`.