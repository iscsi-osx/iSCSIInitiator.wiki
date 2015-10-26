Targets may be discovered dynamically using iSCSI discovery or added manually (static configuration). Dynamic discovery will automatically add all targets found on a particular iSCSI node. Static discovery may be used instead to add specific targets on an iSCSI node. 

### Static Discovery

Targets may be manually added if the target's iSCSI Qualified Name (IQN) or unique identifier (EUI-64) are known, along with the address of the portal that can be used to access the target:

`iscsictl add target <target,portal>`

The `<target>` argument is the iSCSI qualified name (e.g., iqn.2012-06.com.example:target0), while the `<portal>` is a valid IPv4/IPv6 address or valid DNS name of the discovery portal to use and may include an optional port (e.g., 192.168.1.10:3260). A default port of 3260 is assumed if one is not explicitly specified. If the specified target already exists, this command may be used to add additional portals to the target.

#### Example

    $ iscsictl add target iqn.2012-06.com.example:target0,192.168.1.10:3260
    The specified target has been added

    $ iscsictl add target iqn.2012-06.com.example:target0,192.168.1.50:3260
    The specified portal has been added

### Dynamic Discovery (iSCSI SendTargets) 

This method uses the iSCSI discovery (SendTargets) on a discovery portal to find targets and their associated portals. Discovery portals can be added as follows:

`iscsictl add discovery-portal <portal>`

Once one or more discovery portals have been added, the SendTargets discovery method should be enabled:

`iscsictl modify discovery-config -SendTargets <enable | disable>`

In addition, the discovery scan interval may be modified if desired. This interval (specified in seconds) determines how often the iSCSI daemon rescans the discovery portals for new targets:

`iscsictl modify discovery-config -interval <interval>`

An `<interval>` value of 0 indicates that the daemon will not scan discovery portals for the addition or removal of targets (existing targets will not be removed). The discovery configuration, including a list of discovery portals, may be viewed at any time:

`iscsictl list discovery-config`


#### Example

    $ iscsictl add discovery-portal 192.168.1.10
    The discovery portal 192.168.1.10 has been added

    $ iscsictl list discovery-config
    SendTargets: enabled
        interval 5
        discovery-portals: 1
            192.168.1.10  <port 3260, interface default>