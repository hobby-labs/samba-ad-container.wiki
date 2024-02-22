# Check list
- [ ] (1-1) Test primary DC can start
- [ ] (1-2) Test secondary DC can start and join the domain

- [ ] (2-1) Test DC whether it can add groups
- [ ] (2-2) Test DC whether it can add users
- [ ] (2-3) Test DC whether it can search groups
- [ ] (2-4) Test DC whether it can search users
- [ ] (2-5) Test Windows can join to the domain on DC
- [ ] (2-6) Test DC whether it can delete users
- [ ] (2-7) Test DC whether it can delete groups

- [ ] (2-1) Test primary DC can backup its data
- [ ] (2-2) Test primary DC can restore its data
- [ ] (3-1) Test secondary DC can restore its data from primary DC that has restored by the previous test
- [ ] (3-2) Test secondary DC can join to the domain from primary DC that has restored by the previous test
- [ ] (3-3) Windows can join to the domain from primary DC that has restored by the previous test

- [ ] (4-1) Test samba-tool can add groups
- [ ] (4-2) Test samba-tool can add users
- [ ] (4-3) Test samba-tool can search groups
- [ ] (4-4) Test samba-tool can search users
- [ ] (4-5) Test samba-tool can delete groups
- [ ] (4-6) Test samba-tool can delete users

# Procedures
This is a list of procedures for testing.
Some of variables are assumed like below in my environment.

```
domain_fqdn="corp.mysite.example.com"
pdc_ip="192.168.1.71"
sdc_ip="192.168.1.72"
docker_network="office_network"
tag="develop"
```

In this situation, I built new image to test with the tag `develop`.

```
$ docker build -t hobbylabs/samba-ad-container:develop ./pdc
```

# (1) Create new DC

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
$ docker ps | grep pdc01
```

Test the container's log whether any serious errors were outputted.
```
$ docker logs pdc01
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
$ docker ps | grep sdc01
```

Test the container's log whether any serious errors were outputted.
```
$ docker logs sdc01
```

# (2) Preparing DC
Login to primary DC with inheriting variables before testing it.
```
$ docker exec -e domain_fqdn=${domain_fqdn} \
    -e pdc_ip=${pdc_ip} -e sdc_ip=${sdc_ip} \
    -e docker_network=${docker_network} -e tag=${tag} \
    -ti pdc01 bash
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
# samba-tool user create taro p@ssw0rd \
    --rfc2307-from-nss --gecos=taro --uid=taro \
    --uid-number 1001 \
    --gid-number 1001 \
    --home-directory /home/taro \
    --use-username-as-cn --surname="Suzuki" \
    --given-name="Taro" \
    --mail-address=taro@${domain_fqdn} \
    --company="Foo Company."

# samba-tool user create jiro p@ssw0rd \
    --rfc2307-from-nss --gecos=jiro --uid=jiro \
    --uid-number 1002 \
    --gid-number 1001 \
    --home-directory /home/jiro \
    --use-username-as-cn --surname="Tanaka" \
    --given-name="Jiro" \
    --mail-address=jiro@${domain_fqdn} \
    --company="Foo Company."

# samba-tool user create hanako p@ssw0rd \
    --rfc2307-from-nss --gecos=hanako --uid=hanako \
    --uid-number 1003 \
    --gid-number 1002 \
    --home-directory /home/hanako \
    --use-username-as-cn --surname="Kato" \
    --given-name="Hanako" \
    --mail-address=hanako@${domain_fqdn} \
    --company="Foo Company."

# samba-tool user create ryoko p@ssw0rd \
    --rfc2307-from-nss --gecos=ryoko --uid=ryoko \
    --uid-number 1004 \
    --gid-number 1002 \
    --home-directory /home/ryoko \
    --use-username-as-cn --surname="Sato" \
    --given-name="Ryoko" \
    --mail-address=ryoko@${domain_fqdn} \
    --company="Foo Company."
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

## (2-5) Test Windows can join to the domain on DC
* Log in to the Windows
* Set DNS 192.168.1.71
* Join a domain...

## (2-6) Test DC whether it can delete users
```
# samba-tool user delete taro
# samba-tool user delete jiro
```

## (2-7) Test DC whether it can delete groups
```
# samba-tool group delete develop
```



##  (1-4) Backup current data
Run the command on the container to backup.
```
# samba-tool domain backup online --targetdir=/var/tmp/backup --server=127.0.0.1 -UAdministrator%p@ssword0
# ls -l /var/tmp/backup/
> samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSS.tar.bz2
```

Copy the backup file to the host.

```
$ docker cp pdc01:/var/tmp/backup/samba-backup-corp.mysite.example.com-YYYY-MM-DDThh-mm-ss.SSSSS.tar.bz2 ./example/backup
```

## (2-1) Primary dc can restore from the file
```
$ docker run --name rpdc --hostname rpdc \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="BACKUP_FILE" \
    --network office_network \
    --privileged \
    --ip 192.168.1.73 \
    --dns 192.168.1.73 \
    --volume ${PWD}/example/backup:/backup \
    -ti hobbylabs/samba-ad-container:develop
```

List users and groups.
```
$ samba-tool user list --config /var/lib/restored_samba/etc/smb.conf
Administrator
taro-suzuki
Guest
krbtgt

$ samba-tool group list -s /var/lib/restored_samba/etc/smb.conf
Backup Operators
Domain Admins
Domain Controllers
......
```

## (2-2) Another primary dc can restore from the primary dc(2-1)
```
$ docker run --name pdc01 --hostname pdc01 \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="JOINING_DOMAIN" \
    -e DOMAIN_FQDN="corp.mysite.example.com" \
    --network office_network \
    --privileged \
    --ip 192.168.1.71 \
    --dns 192.168.1.71 \
    --dns 192.168.1.73 \
    -ti hobbylabs/samba-ad-container:develop
```

Then run `samba-tool domain demote` to avoid known error.
TODO: This feature will be implemented in the future.

```
$ samba-tool domain demote --remove-other-dead-server=rpdc -U Administrator%p@ssword0
```

## (2-3) Another DC can join to domain(2-2)
```
$ docker run --name bdc01 --hostname bdc01 \
    -e DC_TYPE="SECONDARY_DC" \
    --network office_network \
    --privileged \
    --ip 192.168.1.72 \
    --dns 192.168.1.71 \
    -ti hobbylabs/samba-ad-container:develop
```

## (2-4) Stop `rpdc`
Run the command like below from another terminal.
```
$ docker stop rpdc
$ docker rm rpdc
```

## (2-5) Windows10 can join to the domain
-> OK

## (3-1) Re-backup data from new restored DC
First create and delete a dummy user to avoid error below.
https://www.rough-and-cheap.jp/mediawiki/Samba_AD_DC%E3%81%AE%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%E3%81%A8%E3%83%AA%E3%82%B9%E3%83%88%E3%82%A2

```
samba-tool domain backup offline --targetdir=/home/ubuntu/backup<ldb result>
ERROR(<type 'exceptions.IndexError'>): uncaught exception - list index out of range
  File "/usr/local/samba/lib/python2.7/site-packages/samba/netcmd/__init__.py", line 184, in _run
    return self.run(*args, **kwargs)
  File "/usr/local/samba/lib/python2.7/site-packages/samba/netcmd/domain_backup.py", line 941, in run
    sid = get_sid_for_restore(samdb)
  File "/usr/local/samba/lib/python2.7/site-packages/samba/netcmd/domain_backup.py", line 80, in get_sid_for_restore
    rid = int(res[0].get('rIDNextRID')[0])
```

Run `samba-tool` user create then delete it like below.

```
$ docker exec -ti pdc01 samba-tool user create dummy p@ssword0 -U Administrator%p@ssword0
$ docker exec -ti pdc01 samba-tool user delete dummy -U Administrator%p@ssword0
```

Run the backup command.

```
$ docker exec -ti pdc01 bash -c "mkdir /var/tmp/t && samba-tool domain backup online --targetdir=/var/tmp/t --server=127.0.0.1 -UAdministrator%p@ssword0"
$ docker cp pdc01:/var/tmp/t/. .
$ docker exec -ti pdc01 rm -rf /var/tmp/t

$ rm -f ./example/backup/*
$ cp samba-backup-* ./example/backup/
```

## (3-2) Re-restore PDC

```
$ docker stop pdc01
$ docker rm pdc01

$ docker run --name rpdc --hostname rpdc \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="BACKUP_FILE" \
    --network office_network \
    --privileged \
    --ip 192.168.1.73 \
    --dns 192.168.1.73 \
    --volume ${PWD}/example/backup:/backup \
    -ti hobbylabs/samba-ad-container:develop
```
