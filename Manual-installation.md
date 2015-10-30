#### Normal (manual) Installation


#### Test Installation

The scripts `load.sh` and `unload.sh` are provided for testing purposes.  These scripts load and unload the kernel extension and launch daemon.  Once the kernel extension and daemon have been loaded, the command-line utility `iscsictl` can be used to add targets and login to them.  These scripts need to be re-executed each time the computer is restarted.  This project is a work in progress and a permanent installer will be provided in the future.

The load script copies the kernel extension `iSCSIInitiator.kext` to `/tmp/iSCSIInitiator.kext`, sets permissions appropriately and runs `kextload` to load the extension.  It further copies the daemon to `/tmp/iscsid/` and the daemon's property list to `/System/Library/LaunchDaemons/`, sets permissions of those files appropriately and tells `launchd` to start the daemon.