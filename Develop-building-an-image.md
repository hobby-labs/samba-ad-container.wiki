# Building AD image
You can build an image of AD like below.

```
git clone https://github.com/hobby-labs/samba-ad-container.git
cd samba-ad-container
docker build -t tsutomu/samba-ad-container ./pdc
```

Run a container.

```
docker run -ti tsutomu/samba-ad-container
```