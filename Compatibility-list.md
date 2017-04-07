The following NAS products have been tested for basic operation with the initiator. Known issues when used with these products are also indicated where applicable:

| NAS Product   | Version        |  Compatible   | Known Issues |
| ------------- | -------------- | ------------- | ------------ |
| FreeNAS       | 9.3-RELEASE    | Yes           |              |
| Lacie 2BigNAS | 3.1.7.0        | Yes           |              |
| Lacie 2BigNAS | 4.x            | Yes           |              |
| Netgear ReadyNAS 104 | 6.2  | Yes           |              |
| Synology | DS215/216/1511  | Yes           |            |


The following operating systems (and specified iSCSI targets) have been tested for operation with the initiator:

| OS   | Version       | iSCSI Target | Compatible    | Known Issues  |
| ------------------ | ------------- |--------------| ------------- | ------------- |
| FreeBSD            | 10.2| [ctld](https://www.freebsd.org/cgi/man.cgi?query=ctld&sektion=8)  | Yes | Reports of dropped connections|
| Fedora Server      | 22| tgt (scsi-target-utils) | Yes | |
| Solaris       | 11.2           | COMSTAR               |  Yes           |



If you wish to contribute to this table, please contact the project owners with information regarding the NAS product, version and details regarding any issues that may have been discovered.  If possible, please include a TCP dump and a description of the issue.