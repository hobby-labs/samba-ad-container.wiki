# Run with your smb.conf
samba-ad-container can run with your own smb.conf.
This repository contains example smb.conf for primary DC and secondary DC under the directory `./example/{pdc01,bdc01}/etc/samba/smb.conf`.

```
$ ls -1 ./example/{pdc01,bdc01}/etc/samba/smb.conf
./example/bdc01/etc/samba/smb.conf
./example/pdc01/etc/samba/smb.conf
```

## primary DC
```
docker run --name pdc01 --hostname pdc01 \
    -e DC_TYPE="PRIMARY_DC" \
    --network office_network \
    --privileged \
    --ip 192.168.1.71 \
    --dns 192.168.1.71 \
    --volume ${PWD}/example/pdc01/etc/samba/:/etc/samba/ \
    -ti hobbylabs/samba-ad-container:master
```

## secondary DC
```
docker run --name bdc01 --hostname bdc01 \
    -e DC_TYPE="SECONDARY_DC" \
    --network office_network \
    --privileged \
    --ip 192.168.1.72 \
    --dns 192.168.1.71 \
    --volume ${PWD}/example/bdc01/etc/samba/:/etc/samba/ \
    -ti hobbylabs/samba-ad-container
```
