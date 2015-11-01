------------------------------------------------------------------------

ISCSID(8) BSD System Manager’s Manual

**NAME**

**iscsid** — iSCSI initiator daemon.

**DESCRIPTION**

**iscsid** is a user-space daemon that handles iSCSI session management functions, including login, logout and target discovery. The [iscsictl(8)](iscsictl(8)) command-line utility provides users with access to daemon functions.

**FILES**

 /System/Library/LaunchDaemons/com.github.iscsi-osx.iscsid.plist

This file contains configuration information that is used by launchctl(1) to load the daemon. Superuser access is required to edit this file.

**SEE ALSO**

[iscsictl(8)](iscsictl(8))

**AUTHORS**

Nareg Sinenian ⟨nareg@alum.mit.edu⟩

Mac OS X November 1, 2015 Mac OS X

------------------------------------------------------------------------