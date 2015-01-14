In order to have a notion of all the things that a desktop should provide we create this list.

Functional Requirements

    Applications Management.
        Launch, Kill, List, append, remove applications
        Window Management
        System daemons and "user jobs" management. The user jobs are the tasks that the system perform in background, such as file copy, downloads, software updates, and others.
        Desktop flow management (init session, ..., terminate)

    Data management
        Local and remote file management.
        Security management.
        Users administration.
        Credentials management.
        PGP system integration.
        Secure user and password storage. (Keys ring)
        LDAP and Active Directory integration. (Specific requirement of Nova)
        Privileges escalation. (gksu alike)
        Environment administration. (Desktop wide configurations)
        Support of applications specific configurations. (gsettings alike or something more efficient)
        Look and feel management.
        User experience support. (full help!)

    Hardware management:
        LAN & WiFy
        Fixed and portable storage devices management.
        Processor and RAM usage report.
        Keyboard, mouse, screen, and other devices management.
        Power management.
        Screen resolution and 2nd screen

Non-Functional Requirements

    The whole desktop must not go over 40 mb of memory. 
    The response time must be under 500 ms.
    The different functional parts of the DE should be isolated into modules in order to allow it's adaptation to different environments.



