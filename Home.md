

iSCSI initiator is a software initiator for OS X. It allows machines running OS X to connect to iSCSI targets. It automatically detects and mounts logical units on which users can then create and mount volumes. For more information about the iSCSI standard, see IETF [RFC3720](https://www.ietf.org/rfc/rfc3720.txt).

The initiator includes a command-line utility that allows users to discover and login to iSCSI targets. In addition, the initiator has been designed specifically for OS X and integrates with various OS X subsystems. This allows standard OS X utilities to manage aspects of the initiator. For example, shared secrets used for CHAP authentication are stored in the system keychain and can be modified using the Keychain Access utility. iSCSI disks are mounted as standard OS X disks can may be formatted using Disk Utility. Authorization for various tasks, including login, logout and modifications to the initiator configuration are managed using the OS X authorization database. 

Select one of the topics from the sidebar to get started.