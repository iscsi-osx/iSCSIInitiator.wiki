# Overview

The kernel extension is based on IOKit and uses the SCSI Parallel Family IOKit driver to implement the SCSI stack. The extension itself generates iSCSI protocol data units (PDUs) from SCSI commands passed down from the OS driver stack and parses incoming PDUs to complete tasks. It similarly processes incoming PDUs, parsing them into SCSI responses that are sent back up the SCSI driver stack. 

An IOKit user client class allows a user-space daemon (Launch Daemon) to communicate with the kernel extension. Specifically, the user client allows the daemon to create and remove iSCSI sessions and connections, and to query the kernel for information about active sessions and connections. A separate mach port allows the kernel extension to send notifications to the daemon as needed.
