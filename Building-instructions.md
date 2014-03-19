In this tutorial we will explain the necessary steps to build Moonlight desktop environment. If yoy find any mistake please report it to the mailing list.

### Dependencies
1. GCC 4.6 (available in repositories)
2. CMake 2.8 (available in repositories: debian wheezy, ubuntu 13.04, 13.10)
3. QT 5.2 and its dependencies

> libx11-xcb-dev libxcb-dri2-0-dev libxcb-glx0-dev libxcb-icccm4 libxcb-image0 libxcb-render-util0 libxcb-sync0 libxxf86vm-dev<br>
x11proto-dri2-dev x11proto-gl-dev x11proto-xf86vidmode-dev libglu1-mesa-dev libgl1-mesa-dev mesa-common-dev libdrm-dev libkms1

If you installed QT5.2 manually, you must perform the following configurations:
* After installing we must register the QT5.2 installation path in .bashrc file are inserted the following instructions:

```bash
#QTDIR must point out to qt5.2 installation path
export QTDIR="/opt/Qt5.2.0/5.2.0/gcc_64"
#change by:
#export QTDIR="/opt/Qt5.2.0/5.2.0/gcc" if you use 32 bits.

export PATH=$PATH:"QTDIR/bin"
export CMAKE_PREFIX_PATH="$QTDIR/lib/cmake"
export PKG_CONFIG_PATH="$QTDIR/lib/pkgconfig"

replace library path by the real path where is installed
export LD_LIBRARY_PATH="$QTDIR/lib"
```

Now we are ready to build the system, is important to perform the steps just as shown in here:

1. **LibCppMicroServices**
  1. Download the sources: `git clone https://codecomunidades.uci.cu/moonlight/cppmicroservices.git`
     + In case git command fails, use the following address: `git clone https://10.128.60.232/moonlight/cppmicroservices.git`
     + Visit [this page] (https://codecomunidades.uci.cu/moonlight/moonlightde/wikis/Problemas_con_Git) in case of the occurrence of other mistakes.
  2. Create a folder to compile: `mkdir build` and access to the folder `cd build`
  3. Configure the building of LibC++MicroServices: `cmake .. -DLIBRARY_INSTALL_DIR=/usr/local/lib`. If you wish this library documentation to be generated before executing this step, you must install the package doxygen, the generated documentation is installed in: `/usr/local/share/CppMicroServices/doc/`.
  4. Build: `make`
  5. Install: `sudo checkinstall --pkgname libc++microservices`

2. **Core**
   1. Download the sources: `git clone -b core https://codecomunidades.uci.cu/moonlight/moonlightde.git`
      + In case the git command fails, use the following address `git clone https://10.128.60.232/moonlight/moonlightde.git`
      + Visit [this page] (https://codecomunidades.uci.cu/moonlight/moonlightde/wikis/Problemas_con_Git) in case of the occurrence of other mistakes.
   2. Create a "build" folder inside the folder containing the sources: `mkdir build`.
   3. Configure cmake: `cmake ...`
   4. Build: `make`
   5. Install: `sudo checkinstall --pkgname moonlight-core`

To execute moonlight write the command: `moonlightDEcore`.