# Manage users
This page describes how to manage users and groups.
Replace any ${name_of_val} that appears in several command or explanations.
And this explanations assumes that you created domain component as `DC=corp,DC=mysite,DC=example,DC=com`.

## Prerequisites
Commands in these section assumes that you are in the container already.
You can log in the container by running the command like below.

```
$ docker exec -ti ${container_name} bash
```

```
ex)
$ docker exec -ti pdc01 bash
```

## Change user's password
Run the command like below if you want to change user's password.
This command will change the password of `${user_name}` on Samba in `${container_name}` by the right of the user `Administrator`.

```
# samba-tool user setpassword ${user_name} --newpassword="${users_password}" -U Administrator%{password}
```

```
ex)
# samba-tool user setpassword taro-suzuki --newpassword="tarosP@ssw0rd" -U Administrator%p@ssword0
```

## Add/Delete groups, users etc
There is a nice document in the Samba Wiki about it.
- [User and Group management](https://wiki.samba.org/index.php/User_and_Group_management)

`samba-tool user create` provides options like `--uid-number`, `--home-directory` etc to add attributes.
- [Adding users with samba tool](https://wiki.samba.org/index.php/Adding_users_with_samba_tool)

An example to create a user for Windows and Unix.

```
docker exec -ti pdc01 samba-tool user create taro p@ssw0rd \
    --rfc2307-from-nss --gecos=taro --uid=taro \
    --uid-number 1001 \
    --gid-number 1001 \
    --home-directory /home/taro \
    --use-username-as-cn --surname="Suzuki" \
    --given-name="Taro" \
    --mail-address=taro@corp.mysite.example.com \
    --company="Foo Company."
```

## Add additional attributes to a group
If you want to add other attributes, gidNumber and displayName for example, you can run ldapmodify after the group has added.

```
# docker exec -ti ${container_name} ldapmodify -D "CN=Administrator,CN=Users,DC=corp,DC=mysite,DC=example,DC=com" -w ${password} << EOF
dn: CN=${group_name},CN=Users,DC=corp,DC=mysite,DC=example,DC=com
changetype: modify
add: gidNumber
gidNumber: ${gidNumber}
-
add: displayName
displayName: ${displayName}
EOF
```

## Add additional attributes to a user
If you want to add some other attributes that samba-tool does not provide options, you can add them by ldapmodify like below.

```
# ldapmodify -D "CN=Administrator,CN=Users,DC=corp,DC=mysite,DC=example,DC=com" -w "${password}" << EOF
dn: CN=${user_name},CN=Users,DC=corp,DC=mysite,DC=example,DC=com
changetype: modify
add: employeeType
employeeType: ${employeeType}
-
add: employeeNumber
employeeNumber: ${employeeNumber}
-
add: msDS-PhoneticDisplayName
msDS-PhoneticDisplayName: ${msDS_PhoneticDisplayName}
EOF
```

## List all groups
```
samba-tool group list
```

## List all users
```
samba-tool user list
```

# Other References
https://www.samba.org/samba/docs/current/man-html/samba-tool.8.html
