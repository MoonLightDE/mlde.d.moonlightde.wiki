In this tutorial we will explain the necessary steps to build Moonlight desktop environment. If yoy find any mistake please report it to the mailing list.

### Dependencias
1. GCC 4.6 (available in repositories)
2. CMake 2.8 (available in repositories: debian wheezy, ubuntu 13.04, 13.10)
3. QT 5.2 and its dependencies

> libx11-xcb-dev libxcb-dri2-0-dev libxcb-glx0-dev libxcb-icccm4 libxcb-image0 libxcb-render-util0 libxcb-sync0 libxxf86vm-dev<br>
x11proto-dri2-dev x11proto-gl-dev x11proto-xf86vidmode-dev libglu1-mesa-dev libgl1-mesa-dev mesa-common-dev libdrm-dev libkms1

If you installed QT5.2 manually, you must perform the following configurations:
* Luego de instalar debemos registrar la ruta de instalación de QT5.2 en el archivo .bashrc se insertan las instrucciones siguientes:

