
```
root@debian:# cat /etc/debian_version
11.6
```

```
cd /usr/src
```

```
git clone https://github.com/sems-server/sems.git
```

```
cd sems
```

```
ln -s pkg/deb/buster/ ./debian
```

```
apt-get install debhelper devscripts flite1-dev libcurl4-openssl-dev libev-dev \
libevent-dev libhiredis-dev libmysqlcppconn-dev libspandsp-dev libspeex-dev \
libgsm1-dev libopus-dev libssl-dev libxml2-dev python-dev -y

Note, selecting 'python-dev-is-python2' instead of 'python-dev'
```

```
comment packages in Build-Depends: in debian/control
#               python-dev
#               python-sip-dev
```

```
exclude python modules in debian/rules
EXCLUDED_MODULES=gateway examples mp3 twit ivr conf_auth mailbox pin_collect
```

```
dpkg-buildpackage -rfakeroot -us -uc
```

```
export PATH=$PATH:/usr/local/sbin:/usr/sbin:/sbin
```

```
dpkg -i libsems1-dev_1.7.0~dev_amd64.deb sems_1.7.0~dev_amd64.deb
```
