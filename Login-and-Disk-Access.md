### Manual Login

The target login process is manual by default. Once targets have been discovered using either static or dynamic discovery, a user may login to the target:

`$ iscsictl login <target>[,<portal>]`

The `<portal>` is optional and may be omitted, in which case the initiator will attempt to login on all discovered portals for the specified target, if more than one exists. Upon successful login, the initiator will automatically create any logical units associated with the target. The logout process is similar:

`$ iscsictl logout <target>[,<portal>]`

As in the case of login, the `<portal>` is optional. If omitted, the initiator will logout of all active connections for that target. The initiator will automatically remove any logical units associated with the target before logging out.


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

(Coming soon)

### Disk Access

(Coming soon)

