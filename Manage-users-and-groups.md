# Manage users
This page describes how to manage users and groups from the host of the container.

## Change user's password
Run the command like below if you want to change user's password.
This command will change the password of `${user_name}` on Samba in `${container_name}` by the right of the user `Administrator`.

```
docker exec -ti ${container_name} samba-tool user setpassword ${user_name} --newpassword="NEWPass" -U Administrator
```

## Add a group
```
docker exec -ti ${container_name} samba-tool user setpassword ${user_name} --newpassword="NEWPass" -U Administrator
```