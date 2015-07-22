Client runs as separate system, which is registered to server and communicates by http request with it. 

# Step by step

1) Install client packages from pip or from github

```
# apt-get install python-dev python-pip -y
# pip install vhm-client
``` 

When you run command vhm_check.py the configure file is created with default values.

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

Now set your server and token, that you create on [server](http://localhost/admin/core/server/add/) by WebUI.

```
...
token = 9+rxe!cw9^j8+_m@uw_6t3_!gy+2#hk_w9y!!rw$)z+x0m51tu
server = hostname
...
```

And then you can run command for check tasks

```
vhm_check.py -vvv
```


