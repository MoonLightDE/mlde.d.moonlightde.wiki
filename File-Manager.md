Throwght a simple and functional interface provides a local and remote file browsing over the protocols supported by gvfs. With extensible "file actions" and storage devices management. It its inspired in PCmanFm and NewBreeze.

Depends:
* libfm
* liblxqt
* menu-cache

Functionalities:
* Browse local file systems.
* Browse remote files systems.
* Display desktop.
* Manage bookmarks.


## Arquitecture:
This module is build according to the MVC pattern. There are views, that display the data to the user, models that communicate whit the real file systems and controllers in order to create the bindings between the the parts.