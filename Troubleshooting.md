# In backup process
## `samba-tool domain backup online` will fail when you try to backup new restored DC
If you run `samba-tool domain backup online` on the new restored DC, you might show the error like below.

```
ERROR(<class 'IndexError'>): uncaught exception - list index out of range
  File "/usr/lib/python3/dist-packages/samba/netcmd/__init__.py", line 186, in _run
    return self.run(*args, **kwargs)
  File "/usr/lib/python3/dist-packages/samba/netcmd/domain_backup.py", line 258, in run
    new_sid = get_sid_for_restore(remote_sam)
  File "/usr/lib/python3/dist-packages/samba/netcmd/domain_backup.py", line 81, in get_sid_for_restore
    rid = int(res[0].get('rIDNextRID')[0])
```

You can create (then remove) a temporary user to avoid this error.

```
$ samba-tool user create __dummy__ user_secret -U Administrator%admin_secret
$ samba-tool user delete __dummy__ -U Administrator%admin_secret
```

# In restore process
## `samba-tool domain backup restore` some times fail when CryptSHA256 was enabled to store password

```
ERROR(ldb): uncaught exception - setup_primary_userPassword: generation of a CryptSHA256 password hash failed: (Numerical result out of range)
  File "/usr/lib/python3/dist-packages/samba/netcmd/__init__.py", line 186, in _run
    return self.run(*args, **kwargs)
  File "/usr/lib/python3/dist-packages/samba/netcmd/domain_backup.py", line 615, in run
    update_krbtgt_account_password(samdb)
  File "/usr/lib/python3/dist-packages/samba/upgradehelpers.py", line 671, in update_krbtgt_account_password
    samdb.modify(msg)
```

Backup process sometimes fails if the option `CryptSHA256` and(or) `CryptSHA512` are specified in your smb.conf like below.

```
[global]
        ...
        password hash userPassword schemes = CryptSHA256 CryptSHA512
```

You should comment the line only when you run `samba-tool domain backup restore`.

```
[global]
        ...
        # password hash userPassword schemes = CryptSHA256 CryptSHA512
```

```
docker run --name rpdc --hostname rpdc \
    -e DC_TYPE="PRIMARY_DC" \
    -e RESTORE_FROM="BACKUP_FILE" \
    --volume ${PWD}/example/backup:/backup \
    --volume /var/data/bdc01/etc/samba:/etc/samba \
    ...
    -ti hobbylabs/samba-ad-container
```
