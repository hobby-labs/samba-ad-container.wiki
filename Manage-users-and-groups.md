# Manage users
This page describes how to manage users and groups from the host of the container.
Replace any ${name_of_val} that appears in several command or explanations.

## Change user's password
Run the command like below if you want to change user's password.
This command will change the password of `${user_name}` on Samba in `${container_name}` by the right of the user `Administrator`.

```
# docker exec -ti ${container_name} samba-tool user setpassword ${user_name} --newpassword="NEWPass" -U Administrator%{password}
```

## Add a group
```
# samba-tool group add ${group_name} -U Administrator%{password}
```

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

## Add a user
```
# samba-tool user create ${user_name} ${user_password}
```

You can specify additional attributes like `--uid-number`, `--home-directory` etc.
- [Adding users with samba tool](https://wiki.samba.org/index.php/Adding_users_with_samba_tool)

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

## Add a user to a group
```
# samba-tool group addmembers ${group_name} ${user_name}
```

# References

https://wiki.samba.org/index.php/Adding_users_with_samba_tool


