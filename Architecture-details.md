Moonlight Desktop Environment (DE) is aimed at low-performance devices, for this reason should be reduced as far as possible the consumption of computing resources (RAM and CPU cycles). To meet this goal a component-based architecture is used, which, unlike traditional DE, these are dynamic libraries that are loaded on demand (also known as plug-ins). These contain different features and are managed in the core. A single component must provide a single functionality so that its structure is as simple as possible. Only the core will break this rule because on it will be places common functionalities used throughout the DE.

In the configuration profile the EE core is prompted with which components it should load, once they're loaded the desktop compositor takes over and looks for profile configured widgets and mounts them on the desktop. Then control passes to Qt event stream.

With the goal of reducing inter-component dependencies, communication between them is established through a service layer. Thus greater flexibility in the system is achieved and the communication between them is provided. For more information on the service layer, consult the library documentation <a href="http://cppmicroservices.org/doc_latest/index.html">CppMicroServices</a>, this can be generated from source.

### Components:
* <a href="https://github.com/MoonLightDE/MoonLightDE/wiki/Core-description">Core</a>
* Panel
* Files manager
* Windows manager