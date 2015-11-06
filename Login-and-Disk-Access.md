### Manual Login

The target login process is manual by default. Once targets have been discovered using either static or dynamic discovery, a user may login to the target:

`$ iscsictl login <target>[,<portal>]`

The `<portal>` is optional and may be omitted, in which case the initiator will attempt to login on all discovered portals for the specified target, if more than one exists. Upon successful login, the initiator will automatically create any logical units associated with the target. The logout process is similar:

`$ iscsictl logout <target>[,<portal>]`

As in the case of login, the `<portal>` is optional. If omitted, the initiator will logout of all active connections for that target. The initiator will automatically remove the logical units before logging out.


####Examples

````
$ iscsictl login iqn.2012-06.com.example:target0
Login to <iqn.2012-06.com.example:target0> successful

$ iscsictl logout iqn.2012-06.com.example:target0
Logout of <iqn.2012-06.com.example:target0> successful

$ iscsictl login iqn.2012-06.com.example:target0,192.168.56.2
Login to <iqn.2012-06.com.example:target0,192.168.56.2:3260 interface default> successful

$ iscsictl logout iqn.2012-06.com.example:target0
Logout of <iqn.2012-06.com.example:target0> successful
````

### Automatic Login

The iSCSI launch daemon may be configured to automatically login to specified targets upon startup (either during boot up or thereafter if the daemon is manually loaded). This is specified on a per-target basis by modifying the target's configuration after it has been discovered:

`$ sudo iscsictl modify target-config <target> -auto-login enable`

If enabled, the daemon will iterate over the portals associated with the target and attempt to login to the first portal that is available.  See the [target configuration](Target configuration) page for additional target configuration options.

### Disk Access

The logical units and disks associated with target can be listed for targets with sessions:

````
$ iscsictl list luns
iqn.2012-06.com.example:target0  <id 0, FREEBSD (CTLDISK)>
	LUN 0  <type 0x00, FREEBSD (CTLDISK)>
		disk5  <capacity 4.29 GB>
````

The target identifier is specified next to the target IQN along with descriptive information regarding the target. Each logical unit is also listed along with its SCSI peripheral device type (e.g., 0x00 for block device) and descriptive information regarding the unit. Finally, the disk(s) associated with each logical unit (e.g., /dev/disk5 for LUN 0) and their capacities are indicated.

OS X will automatically mount any volume(s) associated with the logical unit upon login. However, it may be desirable to mount or unmount all volumes associated with a given target:

`$ iscsictl mount iqn.2012-06.com.example:target0`

Similarly:

`$ iscsictl unmount iqn.2012-06.com.example:target0`

Volumes associated with a particular target are automatically unmounted when logging out of a target. When logging into a new target that does not contain any volumes the OS X disk utility manager will prompt users to initialize the disk. Disks may be managed using standard OS X tools.
