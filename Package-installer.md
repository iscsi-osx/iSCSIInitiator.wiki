### Installation Prerequisites

Manual builds of the kernel extension will not be signed and as a result OS X won't load them. Kext signing must therefore be disabled before attempting to install and load the kernel extension. 

Additionally, as of OS X El Capitan, new security measures have been implemented that prevent the installation of files in certain protected system folders (unless the files are placed there by an appropriate installer). 

The following actions are therefore required prior to installation:

 * Prior to El Capitan (that is, OS X versions 10.10 and below) this is achieved by running `sudo nvram boot-args=kext-dev-mode=1`
 * In El Capitan, this is achieved by running `csrutil enable` at the Recover OS terminal window (see the [System Integrity Protection Guide](https://developer.apple.com/library/mac/documentation/Security/Conceptual/System_Integrity_Protection_Guide/KernelExtensions/KernelExtensions.html#//apple_ref/doc/uid/TP40016462-CH4-SW1) for more details).

In both cases, a reboot is required.

### Installation

Download the desired release image file (.dmg), mount and run "Installer.pkg" to install the initiator. Similarly, run "Uninstall.pkg" to remove the initiator from your system. Ensure that no iSCSI targets are connected when updating or removing the initiator software, or you may experience an error during installation.