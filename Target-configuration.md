### Displaying Target Configuration

The comprehensive configuration of a target can be viewed by using the `list` command:

````
$ iscsictl list target-config iqn.2012-06.com.example:target0
iqn.2012-06.com.example:target0 <active, dynamic, sid 0, tpgt 2, tsid 0xbadd>
	auto-login: enabled
	discovery portal: 192.168.56.2
	Configuration:
		MaxConnections 1 (1)
		ErrorRecoveryLevel 0 (0)
		HeaderDigest (crc32c)
		DataDigest (crc32c)
	Authentication: none
		CHAP-name 
		CHAP-secret <unspecified>
	192.168.56.2 <active, cid 0, port 3260, interface default>
		HeaderDigest crc32c
		DataDigest crc32c
		MaxRecvDataSegmentLength 8192
```` 

The state of the target is displayed alongside the target's IQN on the first line.  This is followed by the configuration type of the target (static or dynamic), the initiator session identifier (sid), the target portal group tag (tpgt) and the target session identifier (tsid). The lines below the initial summary line include whether auto-login is enabled for the target, along with the discovery portal that manages the target, which is shown only for dynamic (discovered) targets.

This is followed by session configuration parameters, including the maximum connections, error recovery level, header and data digest, and authentication options. The values shown in parenthesis are the configured values, while the values to the left of that are the negotiated session values.  For inactive targets, only the configured value (those in parentheses) will be shown.

Authentication specifies the target's authentication type (used for the initiator to authenticate the target). This can be, for example, mutual CHAP.  See the [authentication](Authentication) page for more information. 

Finally, the defined portals are shown for the target, including the address, the state (active or inactive), the connection identifier (cid), the port, and the host interface that is used to connect to the target over this portal. If the portal is connected, negotiated parameters, including the header and data digest and the maximum received data segment length are displayed.

### Modifying Target Configuration

The target configuration can be modified using the `modify` command in conjunction with `target-config`:

`$ sudo iscsictl modify target-config <target> [...]`

The parameters `[...]` to be changed are the names of the configurable parameters that are listed in the target configuration listing, which are described in detail below

#### Auto Login

The initiator can automatically login to one or more targets upon startup. This feature can be enabled for a particular target using:

`$ sudo iscsictl modify target-config <target> -auto-login enable`

The feature can be similarly disabled by specifying `disable` instead of `enable`.

#### Maximum Connections

The initiator can connect to a particular target using more than one connection for increased speed and reliability. This flag specifies the maximum number of connections that are allowed by the initiator for a specific target and may be set using:

`$ sudo iscsictl modify target-config <target> -MaxConnections <value>`

The target will have its own internal limit, and the actual limit will be negotiated with the target during the login phase. At the moment, the initiator supports only a single connection per target.

#### Error Recovery Level

The initiator's error recovery level can be set on a per-target basis using the following command:

`$ sudo iscsictl modify target-config <target> -ErrorRecoveryLevel <value>`

The only currently supported value is `0`. Error recovery levels `1` and `2` specified in RFC3720 will be implemented in a future release.

#### Digest

The initiator supports both header and data digests that may be set independently on a per-target basis. Once set, the initiator will attempt to use digest for all subsequent connections to the target. The header digest can be set using:

`$ sudo iscsictl modify target-config <target> -HeaderDigest <value>`

Supported digest values are `none` or `crc32c`. The data digest may be similarly set using:

`$ sudo iscsictl modify target-config <target> -DataDigest <value>`

