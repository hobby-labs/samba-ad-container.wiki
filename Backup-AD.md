# Backup AD
## Constructions

![Construction of AD](https://github.com/hobby-labs/samba-ad-container/blob/master/document/image/0001_BackupAD_0001.png?raw=true)

This instruction will backup data of primary AD `pac01`.
On the other hand, we will backup data of `bdc01` only configuration files.
Backup AD(secondary DC) is enough to backup only configuratrion files becuase data will be restored from parimary AD.

## Backup strategies
We have to backup data from some nodes like below.
- Backup data that contains data and configs of pdc01
- Backup configs of bdc01

![Construction of AD](https://github.com/hobby-labs/samba-ad-container/blob/master/document/image/0001_BackupAD_0002.svg?raw=true)