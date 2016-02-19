# Changing the password

_Security note_: The waggle images come with default password "waggle" for both root and user "waggle". To avoid unsolicited access to the node, please change the passwords using the linux command "passwd":

```bash
passwd root
passwd waggle
passwd <user> # in case you are not using the waggle image
```

As root user, specify the beehive sever IP address or URL and run the configure script.

```bash
cd /usr/lib/waggle/nodecontroller
BEEHIVE_HOST=<ip> ./configure
```

For more details see the node controller [README.md](../nodecontroller/README.md).

# Configuring guest nodes and sensors
TODO: add sensor ?

# View results from server
TODO: results from our server or user server ?