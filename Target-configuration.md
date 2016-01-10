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

The parameters `[...]` to be changed are the names of the configurable parameters that are listed in the target configuration listing. For example, the following command will enable auto-login:

    $ sudo iscsictl modify target-config iqn.2012-06.com.example:target0 -auto-login enable

The parameters are case insensitive and a full list of parameters and their allowed values are shown in the table below:

| Parameter          | Values            | Comments                         |
|--------------------|-------------------|----------------------------------|
| auto-login         | enable or disable |                                  |
| MaxConnections     | 1                 | Only single connection supported |
| ErrorRecoveryLevel | 0, 1, or 2        |                                  |
| HeaderDigest       | none or crc32c    |                                  |
| DataDigest         | none or crc32c    |                                  |
| CHAP-name          | <string>          | See [authentication](Authentication)               |
| CHAP-secret        | <string>          | See [authentication](Authentication)               |