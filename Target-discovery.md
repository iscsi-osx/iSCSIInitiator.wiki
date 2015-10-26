Targets may be discovered dynamically using iSCSI discovery or added manually (static configuration). Dynamic discovery will automatically add all targets found on a particular iSCSI node. Static discovery may be used instead to add specific targets on an iSCSI node. 

### Dynamic Discovery (iSCSI SendTargets) 

This method uses the iSCSI discovery (SendTargets) on a discovery portal to find targets and their associated portals. Discovery portals can be added as follows:

`$ iscsictl add discovery-portal portal`

Where `portal` is a valid IPv4/IPv6 address or valid DNS name of the discovery portal to use and may include an optional port (e.g., `192.168.1.10:3260`). A default port of 3260 is assumed if one is not explicitly specified.