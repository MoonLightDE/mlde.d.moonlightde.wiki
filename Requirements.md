Functional Requirements

1. Applications management.
  1. Launch
  1. Kill
  1. List
  1. Append
  1. remove applications.

1. System process management.
  1. List.
  1. Start.
  1. Stop.
  1. Restart.
  1. Enable autostart.
  1. Disable autostart.
  
1. Background user tasks management (tasks that the user perform in background, such as file copy, downloads, software updates, and others)
  1. Show status.
  1. Cancel.
  1. Pause (if possible).
  1. Resume (if possible).
  1. Show progress (if possible)
  1. Queue management.
    1. Add.
    1. Remove.
    1. Change order.

1. Session management (according to the system capabilities).
  1. Suspend.
  1. Hibernate.
  1. Shutdown.
  1. Reboot.
  1. Switch user.
  1. Block session.
  1. Terminate session.

1. File system management.
  1. Display folder content.
  1. Display file properties.
  1. Open folder.
  1. Open file.
  1. Remove file/folder.
  1. Rename file/folder.
  1. Copy file/folder.
  1. Move file/folder.
  1. Create from template file/folder.
  1. Show/hide protected files.
  1. Sort folder content.
  1. Mount remote file system (according to the system capabilities). 
  1. Unmount remote file system (according to the system capabilities).
  1. List available remote file systems (according to the system capabilities).

1. Data management
  1. Local and remote file management.
  1. Security management.
   1. Users administration.
   1. Credentials management.
    1. PGP system integration.
    1. Secure user and password storage. (Keys ring)
   1. LDAP and Active Directory integration. (Specific requirement of Nova)
   1. Privileges escalation. (gksu alike)
   1. Environment administration. (Desktop wide configurations)
  1. Support of applications specific configurations. (gsettings alike or something more efficient)
  1. Look and feel management.
  1. User experience support. (full help!)
1. Hardware management:
  1. Fixed and portable storage devices management.
  1. Processor and RAM usage report.
  1. Keyboard, mouse, screen, and other devices management.
  1. Power management.

Non-Functional Requirements
Presentation:
* The folder content must be displayed into the 

1. The whole desktop must not go over 40 mb of memory.
2. The responce time must be under 500 ms.
