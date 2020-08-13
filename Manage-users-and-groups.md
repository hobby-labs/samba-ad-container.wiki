# Manage users
## Change user's password
Run the command like below if you want to change user's password.
This command will change the password of ${user_name} on Samba in ${container_name} by the right of the user Administrator.

```
docker exec -ti ${container_name} samba-tool user setpassword ${user_name} --newpassword="NEWPass" -U Administrator
```