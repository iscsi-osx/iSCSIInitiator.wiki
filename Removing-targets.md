### Removing Static Targets

Targets (and portals) that were configured using static discovery may be removed:

`$ iscsictl remove <target>[,<portal>]`

If a specific portal is not specified, the target and all associated portals are removed (the target must not have an active session). If the portal is specified then only that portal is removed (if the portal is not active). 

#### Examples

````
$ iscsictl remove target iqn.2012-06.com.example:target0,192.168.1.10:3260
The specified portal was removed

$ iscsictl add target iqn.2012-06.com.example:target0,192.168.1.50:3260
The specified target was removed
````
