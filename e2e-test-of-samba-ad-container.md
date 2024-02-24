# Check list
- [ ] (1-1) Test primary DC can start
- [ ] (1-2) Test secondary DC can start and join the domain

- [ ] (2-1) Test DC whether it can add groups
- [ ] (2-2) Test DC whether it can add users
- [ ] (2-3) Test DC whether it can search groups
- [ ] (2-4) Test DC whether it can search users
- [ ] (2-5) Delegate joining machines to a domain
- [ ] (2-6) Test Windows can join to the domain
- [ ] (2-7) Test DC whether it can delete users
- [ ] (2-8) Test DC whether it can delete groups

- [ ] (3-1) Test primary DC can backup its data

- [ ] (4-1) Test primary DC can restore its data
- [ ] (4-2) Test secondary DC can restore its data and join a domain from primary DC that has restored by the previous test

- [ ] (5-1) Test DC whether it can add groups
- [ ] (5-2) Test DC whether it can add users
- [ ] (5-3) Test DC whether it can search groups
- [ ] (5-4) Test DC whether it can search users
- [ ] (5-5) Test Windows can join to the domain
- [ ] (5-6) Test DC whether it can delete users
- [ ] (5-7) Test DC whether it can delete groups

# Procedures
This is a list of procedures for testing.
Some of variables are assumed like below in my environment.

```
domain_fqdn="corp.mysite.example.com"
pdc_ip="192.168.1.71"
sdc_ip="192.168.1.72"
rpdc_ip="192.168.1.73"
docker_network="office_network"
tag="develop"
```

In this situation, I built new image to test with the tag `develop`.

```
$ docker build -t hobbylabs/samba-ad-container:${tag} ./pdc
```

# (1) Create new DC and test

## (1-1) Test primary DC can start
Run the primary DC container.
```
$ docker run --name pdc01 --hostname pdc01 \
    -e DC_TYPE="PRIMARY_DC" \
    -e DOMAIN_FQDN="${domain_fqdn}" \
    --network ${docker_network} \
    --privileged \
    --ip ${pdc_ip} \
    --dns ${pdc_ip} \
    -d hobbylabs/samba-ad-container:${tag}
```

Test the container is running. You should wait and watch a few minutes to the container launch completely.
```
$ docker ps
```

Test the container's log whether any serious errors were outputted.
```
$ docker logs pdc01
```

Test an authentication.
```
$ docker exec -ti pdc01 smbclient -L ${pdc_ip} -U Administrator%p@ssword0
> 
>         Sharename       Type      Comment
>         ---------       ----      -------
>         sysvol          Disk
>         netlogon        Disk
>         IPC$            IPC       IPC Service (Samba 4.15.13-Ubuntu)
> SMB1 disabled -- no workgroup available
```

##  (1-2) Test secondary DC can start and join the domain
Run the secondary DC container.
```
$ docker run --name sdc01 --hostname sdc01 \
    -e DC_TYPE="SECONDARY_DC" \
    --network ${docker_network} \
    --privileged \
    --ip ${sdc_ip} \
    --dns ${pdc_ip} \
    -d hobbylabs/samba-ad-container:${tag}
```

Test the container is running. You should wait and watch a few minutes to the container launch completely.
```
$ docker ps
```

Test the container's log whether any serious errors were outputted.
```
$ docker logs sdc01
```

Test an authentication.
```
$ docker exec -ti sdc01 smbclient -L ${sdc_ip} -U Administrator%p@ssword0
> 
>         Sharename       Type      Comment
>         ---------       ----      -------
>         sysvol          Disk
>         netlogon        Disk
>         IPC$            IPC       IPC Service (Samba 4.15.13-Ubuntu)
> SMB1 disabled -- no workgroup available
```

## (1-3)

# (2) Preparing DC
Log in to primary DC with inheriting variables before testing it.
```
$ docker exec -e domain_fqdn=${domain_fqdn} \
    -e pdc_ip=${pdc_ip} -e sdc_ip=${sdc_ip} \
    -e docker_network=${docker_network} -e tag=${tag} \
    -ti pdc01 bash

# echo "pdc_ip=${pdc_ip}, sdc_ip=${sdc_ip}, docker_network=${docker_network}, tag=${tag}"
> pdc_ip=...
```

## (2-1) Test DC whether it can add groups
Add new group.
```
# # Sed front value of domain FQDN as nis-domain. Ex: "corp.mysite.example.com" -> "corp"
# samba-tool group add develop --nis-domain=${domain_fqdn%%.*} --gid-number=1001
# samba-tool group add sales   --nis-domain=${domain_fqdn%%.*} --gid-number=1002
```

## (2-2) Test DC whether it can add users
Add new users.
```
# samba-tool user create taro p@ssword1 \
    --gecos=taro --uid=taro --uid-number 1001 --gid-number 1001 \
    --home-directory /home/taro --use-username-as-cn --surname="Suzuki" \
    --given-name="Taro" --mail-address=taro@${domain_fqdn} --company="Foo Company."

# samba-tool user create jiro p@ssword2 \
    --gecos=jiro --uid=jiro --uid-number 1002 --gid-number 1001 \
    --home-directory /home/jiro --use-username-as-cn --surname="Tanaka" \
    --given-name="Jiro" --mail-address=jiro@${domain_fqdn} --company="Foo Company."

# samba-tool user create hanako p@ssword3 \
    --gecos=hanako --uid=hanako --uid-number 1003 --gid-number 1002 \
    --home-directory /home/hanako --use-username-as-cn --surname="Kato" \
    --given-name="Hanako" --mail-address=hanako@${domain_fqdn} --company="Foo Company."

# samba-tool user create ryoko p@ssword4 \
    --gecos=ryoko --uid=ryoko --uid-number 1004 --gid-number 1002 \
    --home-directory /home/ryoko --use-username-as-cn --surname="Sato" \
    --given-name="Ryoko" --mail-address=ryoko@${domain_fqdn} --company="Foo Company."
```

Add new users to groups.

```
# samba-tool group addmembers develop taro
# samba-tool group addmembers develop jiro
# samba-tool group addmembers sales hanako
# samba-tool group addmembers sales ryoko
```

Test authentications of users.

```
# smbclient -L ${pdc_ip} -U taro%p@ssword1
# smbclient -L ${sdc_ip} -U jiro%p@ssword2
# smbclient -L ${pdc_ip} -U hanako%p@ssword3
# smbclient -L ${sdc_ip} -U ryoko%p@ssword4
```

## (2-3) Test DC whether it can search groups
A command below can search groups `develop` and `sales`.
```
# samba-tool group list
```

## (2-4) Test DC whether it can search users
A command below can search users `taro`, `jiro`, `hanako`, `ryoko`.
```
# samba-tool user list
```

## (2-5) Delegate joining machines to a domain
Deletega joining machines to a domain at sales group by using `Active Directory Users and Computers`. Please exchange the name of group `supporters` to `sales` if you will follow the instruction below.

* excerpt from [Delegation/Joining Machines to a Domain](https://wiki.samba.org/index.php/Delegation/Joining_Machines_to_a_Domain))  
```
* Open the Active Directory Users and Computers (ADUC) console as domain administrator.
* Create a new group supporters.
* Right-click to the Computer container and select Delegate control.
* Click Next.
* Click Add and select the group supporters and click Next.
* Select Create a custom task to delegate and click Next.
* Select Only the following objects in the folder and check Computer objects from the list. Additionally select the options Create selected objects in the folder and Delete selected objects in this folder. Click Next.
* Select General and Property-specific, select the following permissions from the list.
* Reset password
* Read and write account restrictions
* Read and write DNS host name attributes
* Validated write to DNS host name
* Validated write to service principal name
* Write servicePrincipalName
* Click Next.
* Click Finish.
```

Alternative way, by using PowerShell.  
* excerpt from [How to delegate LDAP permissions to join computers to domain](https://www.sevecek.com/EnglishPages/Lists/Posts/Post.aspx?ID=48))  
```
$user = 'gps\SCCM Client Computer Joiners'
$ou = 'OU=SCCM Test Clients,OU=SCCM,OU=Service,OU=Company,DC=gopas,DC=virtual'

DSACLS $ou /R $user

DSACLS $ou /I:S /G "$($user):GR;;computer"
DSACLS $ou /I:S /G "$($user):CA;Reset Password;computer"
DSACLS $ou /I:S /G "$($user):WP;pwdLastSet;computer"
DSACLS $ou /I:S /G "$($user):WP;Logon Information;computer"
DSACLS $ou /I:S /G "$($user):WP;description;computer"
DSACLS $ou /I:S /G "$($user):WP;displayName;computer"
DSACLS $ou /I:S /G "$($user):WP;sAMAccountName;computer"
DSACLS $ou /I:S /G "$($user):WP;DNS Host Name Attributes;computer"
DSACLS $ou /I:S /G "$($user):WP;Account Restrictions;computer"
DSACLS $ou /I:S /G "$($user):WP;servicePrincipalName;computer"
DSACLS $ou /I:S /G "$($user):CC;computer;organizationalUnit"
```

## (2-6) Test Windows can join to the domain
* Log in to the Windows with computer's user
* Set DNS 192.168.1.71
* `Settings` -> `System` -> `About` -> `Advanced system settings` -> `Computer Name` tab -> `Change` -> `Domain` radio button in Member of section
* Enter the name of domain `corp.mysite.example.com` -> `OK`
* Enter account name and password(eg. taro, p@ssword1). -> `OK`

You will see a dialog succeeded in joining a domain.
Please follow the instructions that the Windows said.

## (2-7) Test DC whether it can delete users
```
# samba-tool user delete taro
# samba-tool user delete jiro
```

## (2-8) Test DC whether it can delete groups
```
# samba-tool group delete develop
```

# Backup

## (3-1) Backup current data
Run the command on the container to backup.
```
# samba-tool domain backup online --targetdir=/var/tmp/backup --server=127.0.0.1 -UAdministrator%p@ssword0
# ls -l /var/tmp/backup/
> samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSS.tar.bz2
```

Copy the backup file to the host.

```
host ~$ mkdir backup
host ~$ docker cp pdc01:/var/tmp/backup/samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSS.tar.bz2 ./backup
```

Remove containers to proceed next test cases.

```
host ~$ docker stop sdc01
host ~$ docker stop pdc01
host ~$ docker rm   sdc01
host ~$ docker rm   pdc01
```

# Restore

## (4-1) Test primary DC can restore its data
We are going to take a storagtegy [on wiki(Strategies of backup and restore AD)](https://github.com/hobby-labs/samba-ad-container/wiki/Strategies-of-backup-and-restore-AD) and instructions [README.md(Backup and restore)](https://github.com/hobby-labs/samba-ad-container?tab=readme-ov-file#backup-and-restore) to restore primary DC as same name `pdc01` previously.  
First, we have to create a temporary PDC named `rpdc` that its name is different from `pdc01` that was running as PDC previously.
IP of `rpdc` must be different from original `pdc01's`.

```
$ docker run --name rpdc --hostname rpdc \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="BACKUP_FILE" \
    --network ${docker_network} \
    --privileged \
    --ip ${rpdc_ip} \
    --dns ${rpdc_ip} \
    --volume ./backup:/backup \
    -d hobbylabs/samba-ad-container:${tag}
```

List users and groups to test.
```
$ docker exec -ti rpdc samba-tool user list --config /var/lib/restored_samba/etc/smb.conf
Administrator
hanako
ryoko
...

$ docker exec -ti rpdc samba-tool group list -s /var/lib/restored_samba/etc/smb.conf
Backup Operators
Domain Admins
Domain Controllers
sales
......
```

Run `pdc01` with same as its previous IP.
We have to specify rpdc(${rpdc_ip}) as secondary DNS to inherit `rpdc's` data.
```
$ docker run --name pdc01 --hostname pdc01 \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="JOINING_DOMAIN" \
    -e DOMAIN_FQDN="${domain_fqdn}" \
    --network ${docker_network} \
    --privileged \
    --ip ${pdc_ip} \
    --dns ${pdc_ip} \
    --dns ${rpdc_ip} \
    -d -ti hobbylabs/samba-ad-container:${tag}

$ docker ps
$ docker logs pdc01
```

This container has a feature to demote `rpdc` automatically after new PDC has succeeded in launching.
You do not have to run `samba-tool domain demote` manually.  

```
$ # Authentications of taro and jiro will be failed
$ docker exec -ti pdc01 smbclient -L ${pdc_ip} -U taro%p@ssword1
$ docker exec -ti pdc01 smbclient -L ${pdc_ip} -U jiro%p@ssword2
$ docker exec -ti pdc01 smbclient -L ${pdc_ip} -U hanako%p@ssword3
$ docker exec -ti pdc01 smbclient -L ${pdc_ip} -U ryoko%p@ssword4
```

## (4-2) Test secondary DC can restore its data and join a domain from primary DC that has restored by the previous test
```
$ docker run --name sdc01 --hostname sdc01 \
    -e DC_TYPE="SECONDARY_DC" \
    --network ${docker_network} \
    --privileged \
    --ip ${sdc_ip} \
    --dns ${pdc_ip} \
    -d -ti hobbylabs/samba-ad-container:${tag}

$ docker ps
$ docker logs sdc01

$ # Authentications of taro and jiro will be failed
$ docker exec -ti pdc01 smbclient -L ${sdc_ip} -U taro%p@ssword1
$ docker exec -ti pdc01 smbclient -L ${sdc_ip} -U jiro%p@ssword2
$ docker exec -ti pdc01 smbclient -L ${sdc_ip} -U hanako%p@ssword3
$ docker exec -ti pdc01 smbclient -L ${sdc_ip} -U ryoko%p@ssword4
```

# (5) Test restored DC
Log in to secondary DC with inheriting variables before testing it.
```
$ docker exec -e domain_fqdn=${domain_fqdn} \
    -e pdc_ip=${pdc_ip} -e sdc_ip=${sdc_ip} \
    -e docker_network=${docker_network} -e tag=${tag} \
    -ti sdc01 bash
```

## (5-1) Test DC whether it can add groups
```
# # Sed front value of domain FQDN as nis-domain. Ex: "corp.mysite.example.com" -> "corp"
# samba-tool group add develop --nis-domain=${domain_fqdn%%.*} --gid-number=1001
```

## (5-2) Test DC whether it can add users
```
# samba-tool user create taro p@ssword1 \
    --gecos=taro --uid=taro --uid-number 1001 --gid-number 1001 \
    --home-directory /home/taro --use-username-as-cn --surname="Suzuki" \
    --given-name="Taro" --mail-address=taro@${domain_fqdn} --company="Foo Company."

# samba-tool user create jiro p@ssword2 \
    --gecos=jiro --uid=jiro --uid-number 1002 --gid-number 1001 \
    --home-directory /home/jiro --use-username-as-cn --surname="Tanaka" \
    --given-name="Jiro" --mail-address=jiro@${domain_fqdn} --company="Foo Company."
```

```
# samba-tool group addmembers develop taro
# samba-tool group addmembers develop jiro
```

```
# smbclient -L ${pdc_ip} -U taro%p@ssword1
# smbclient -L ${sdc_ip} -U jiro%p@ssword2
# smbclient -L ${pdc_ip} -U hanako%p@ssword3
# smbclient -L ${sdc_ip} -U ryoko%p@ssword4
```

## (5-3) Test DC whether it can search groups
```
# samba-tool group list
```
## (5-4) Test DC whether it can search users
```
# samba-tool user list
```

## (5-5) Test Windows can join to the domain
* Log in to the Windows
* Set DNS 192.168.1.71
* Join a domain...

## (5-6) Test DC whether it can delete users
```
# samba-tool user delete hanako
# samba-tool user delete ryoko
```

## (5-7) Test DC whether it can delete groups
```
# samba-tool group delete sales
```

# (6) Post process

## (6-1) Test rpdc can be stopped
```
$ docker stop rpdc
$ docker rm rpdc
```
