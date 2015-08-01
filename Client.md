Client runs as separate system, which is registered to server and communicates by http request with it. 

# Step by step

1) Install client packages from pip

```
# apt-get install python-dev python-pip -y
# pip install vhm-client
``` 

or from github following steps for installation.

```
# apt-get install python-psutil python-dev subversion -y
# svn co https://github.com/Pajinek/vhm/trunk/tools
```

2) When you run command vhm_check.py the configure file is created with default values.

```
# vhm_check.py 
ERROR:root:it's not possible to connect http:///xmlrpc/

# cat /etc/vhm.conf
[client]
token = 
server = 
verbose = 0
ssl_enable = False
monitoring = False
webproject = False

[webproject]
group = webuser
file = /etc/uwsgi/config.xml

[smtp]
```

3) Now set your server and token, that you create on [server](http://localhost/admin/core/server/add/) by WebUI.

```
...
token = 9+rxe!cw9^j8+_m@uw_6t3_!gy+2#hk_w9y!!rw$)z+x0m51tu
server = hostname
...
```

And then you can run command for check tasks

```
# vhm_check.py -vvv
```

![client added](https://raw.githubusercontent.com/Pajinek/vhm/master/doc/images/client_add.png)

## Run remote command

Basic functionality is remote running script. Go to server on following page [Home  > Xmlrpc  > Action servers  > Add action server](http://localhost/admin/xmlrpc/actionserver/add/) and create script. Only fill field Command, Command Type is set default to value "0"

```
Command: free
```

On client run command

```
# vhm_check.py
```

And on WebUi you find result of the command

Result:
```
total used free shared buffers cached
Mem: 11989104 11741576 247528 1759112 384048 4773192
-/+ buffers/cache: 6584336 5404768
Swap: 6037500 70724 5966776
```


![client command](https://raw.githubusercontent.com/Pajinek/vhm/master/doc/images/client_run.png)