# Backup AD
## Constructions

![Construction of AD](https://github.com/hobby-labs/samba-ad-container/blob/master/document/image/0001_BackupAD_0001.svg?raw=true)

This instruction will backup data of primary AD `pac01`.
On the other hand, we will backup data of `bdc01` only configuration files.
Backup AD(secondary DC) is enough to backup only configuratrion files becuase data will be restored from parimary AD.

## Backup strategies
We have to backup data from some nodes like below.
- Backup data that contains data and configs of pdc01
- Backup configs of bdc01

![Construction of AD](https://github.com/hobby-labs/samba-ad-container/blob/master/document/image/0001_BackupAD_0002.svg?raw=true)

## Restore strategies
We have to restore temporary server first if you want to restore to the host that has same name due to some limitations of Samba.

![Construction of AD](https://github.com/hobby-labs/samba-ad-container/blob/master/document/image/0001_BackupAD_0003.svg?raw=true)

* There are some annoyances
  * Having to use a different directory to the default installation location.
  * Having to specify a different DC server-name to what was previously in your network.

* To minimize these annoyances, these method we can use.
  * Restore the backup-file onto the temporary DC and start Samba.
  * Rejoin the original DCs to the temporary DC one at a time. You can re-use the same server-name and default installation location during the join.
  * Once all the original DCs have joined the restored domain, you can remove the temporary DC (i.e. using 'samba-tool domain demote'). Your network of DCs should now be exactly the same as it was previously (except hopefully now in a valid working state!).

[Back up and Restoring a Samba AD DC](https://wiki.samba.org/index.php/Back_up_and_Restoring_a_Samba_AD_DC)

## Backup instructions
Online backup will backup all domain data and configs, but not replication information.
Get backup data from pdc01.

- Backup the pdc01 resources
```
hpdc~ # # "secret" is a password of the Administrator
hpdc~ # docker exec -ti pdc01 samba-tool domain backup online --targetdir=/var/tmp --server=192.168.1.71 -UAdministrator%secret
hpdc~ # docker cp pdc01:/var/tmp/samba-backup-* .
hpdc~ # docker exec -ti pdc01 rm -f /var/tmp/samba-backup-*
```

- Backup the bdc01 resources
```
hbdc~ # docker cp bdc01:/etc/samba/smb.conf .
```

If you have additional configuration files like including from smb.conf, you also have to backup them.
Additionally, if you have files that are sharing as file server, you have to also backup them.
Please let me skip the details of the instructions.

After this operation, assuming that the **pdc01 had broken for some reasons**.

# Restore AD
You have to restore data as temporary AD if you want to restore data to the new host named **pdc01** same as old one finally.

TODO: I should write that how to prepare base tmppdc, pdc01 and bdc01 first.

```
hpdc~# docker cp samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSSS.tar.bz2 tmppdc:/var/tmp
hpdc~# samba-tool domain backup restore \
           --backup-file=/var/tmp/samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSSS.tar.bz2 \
           --newservername=tmppdc --targetdir=/var/lib/sambatmp
hpdc~# samba -s /var/tmp/sambapdc/etc/smb.conf
```

## Join
**pdc01** join the domain on the **tmppdc**.

```
hpdc~# docker exec -ti pdc01 samba-tool domain join corp.mysite.example.com DC -U Administrator%secret
hpdc~# docker exec -ti pdc01 /usr/sbin/samba
```

### Move roles
To restore original host name completely, current primary AD have to transfer roles to target DC that will be new AD first.
Show current roles on primary AD.

```
hpdc~# docker exec -ti pdc01 samba-tool fsmo show 2> /dev/null
SchemaMasterRole owner: CN=NTDS Settings,CN=TMPPDC,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=corp,DC=mysite,DC=example,DC=com
InfrastructureMasterRole owner: CN=NTDS Settings,CN=TMPPDC,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=corp,DC=mysite,DC=example,DC=com
......
```

Move roles to pdc01.

```
hpdc~# docker exec -ti pdc01 samba-tool fsmo transfer --role=all -U Administrator%secret
hpdc~# docker exec -ti pdc01 samba-tool fsmo show 2> /dev/null
SchemaMasterRole owner: CN=NTDS Settings,CN=PDC01,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=corp,DC=mysite,DC=example,DC=com
InfrastructureMasterRole owner: CN=NTDS Settings,CN=PDC01,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=corp,DC=mysite,DC=example,DC=com
......
```

## Domain demote
After move roles to **pdc01**, you can demote **temppdc**.

```
hpdc~# docker exec -ti tmppdc samba-tool domain demote --configfile /var/lib/sambatmp/etc/smb.conf -U Administrator%secret
```

## Join bdc01
You can join **bdc01** to **pdc01** as secondary DC.

```
hbdc~# docker exec -ti bdc01 samba-tool domain join corp.mysite.example.com DC -U Administrator%secret
hbdc~# # Restore smb.conf and other configurations if you backuped them.
hbdc~# docker exec -ti bdc01 /usr/sbin/samba
```

