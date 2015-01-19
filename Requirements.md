## Functional Requirements (todo: link to prototypes)

1. Applications management.
  1. Start.
  1. Stop.
  1. List.
    1. Favorite applications.
    1. User applications.
    1. Settings applications.
  1. Set application as favorite.
  1. Unset application as favorite.

1.  Modules management.
  1. List.
  1. Start.
  1. Stop.
  1. Restart.
  1. Change start order.
  1. Enable autostart.
  1. Disable autostart.

1. System process management.
  1. List.
  1. Start.
  1. Stop.
  1. Restart.
  1. Enable autostart.
  1. Disable autostart.


1. System browsing
  1. File system management.
    1. Display file/folder properties.
    1. Open folder in new Window.
    1. Open folder in new Tab.
    1. Open file.
    1. Open file with an specific application.
    1. Set default application for open a given file type (mimetype).
    1. Remove file/folder (parallel or queued).
    1. Rename file/folder.
    1. Copy file/folder (parallel or queued).
    1. Send to favorite places (parallel or queued).
    1. Move file/folder (parallel or queued).
    1. Create from template file/folder.
    1. Change file/folder permissions.
    1. Show/hide hidden files.
    1. Sort folder content.
    1. File system management as another user.

  1. Network file system management.
    1. List mounted remote file systems.
    1. List available remote file systems (according to the system capabilities).
    1. Mount remote file system (according to the system capabilities). 
    1. Unmount remote file system (according to the system capabilities).
    1. Enable/Disable file system mount on login.   
    
  1. Removable storage devices management.
    1. List removable storage devices.
    1. Display available actions for removable storage devices.
      1. Mount.
      1. Unmount.
      1. Remove.
      1. Format.

  1. Favorites places management.
    1. List favorite places.
    1. Display available actions for favorite places.
      1. Add favorite place.
      1. Remove favorite place.

1. Background user tasks management (tasks that the user perform in background, such as file copy, downloads, software updates, and others)
  1. Show status.
  1. Cancel.
  1. Pause (if possible).
  1. Resume (if possible).
  1. Show progress (if possible)
  1. Queue management.
    1. Remove.
    1. Change order.

1. Session management (according to the system capabilities).
  1. Suspend.
  1. Hibernate.
  1. Shutdown.
  1. Reboot.
  1. Switch user.
  1. Lock session.
  1. Logout.

1. Look and Feel management
  1. List available "qss" themes.
  1. Set "qss" theme.
  1. List available icon themes.
  1. Set icon theme.

1. Help
  1. Show first use help.
  1. Show usage tips.
  1. Enable/Disable tips. 

1. Applications indicators management.
  1. Display indicators area.
  1. Select indicators to be displayed.
  1. Shrink indicators list.
  1. Extend indicators list.

1. Windows management
  1. Show all open windows.
  1. Show open windows per desktop.
  1. Minimize.
  1. Maximize. 
  1. Close.
  1. Raise.
  1. Move window to another desktop.

1. Notifications management.
  1. Display notification. 
  1. Update notification.
  1. Display notifications list.
  1. Dismiss notification.
  1. Display notifications actions.
   1. Perform notification action.

1. Date and time management.
  1. Show date and time.
  1. Show timezone.
  1. Set timezone.
  1. Show calendar.
  1. Set date and time.
  1. Show events.
  1. Create event.
  1. Remove event.
  1. Alert for incoming events.

1. Desktop management.
  1. Display desktop files&folders.
  1. Display background wallpaper.
  1. Change desktop items position.
  1. Record desktop items position.
  1. Sort desktop items.
  1. Change wallpaper.
  1. Display file operations.
  1. Display desktop properties.
  1. Display screen properties.

1. Screen management.
  1. Display available screen geometries.
  1. Set screen geometry.
  1. Display screens status.
  1. Enable/Disable screen.
  1. Change screens mode (mirror, extend).

1. Users management
  1. Change user name.
  1. Change user password.
  1. Enable/Disable auto startup.
  1. Add user (as root).
  1. Remove user (as root).
  1. List users.

1. Environment variables management (*****)
  1. Set variable.
  1. Unset variable.
  1. Notify update.
  1. Set application specific variable.
  1. Unset application specific variable.

## Non-Functional Requirements

### Presentation: (fix: group with the FR)
* Display a bottom panel for quick system navigation. 
* Applications list must be displayed into a dash wish must be accessible from the bottom panel.
* Display open windows in a list inside the bottom panel.
* Display applications indicators inside the bottom panel.
* Display date and time at the bottom panel.

* Notifications are listed in a panel at the right side of the screen.
* Background user tasks are displayed at the bottom of the screen behind the notifications.
* Font size must be adapted to the screen size.

### Performance
1. The whole desktop must not go over 20 mb of memory.
2. The responce time must be under 500 ms.
