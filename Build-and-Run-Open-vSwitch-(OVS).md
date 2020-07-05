主要参考：http://www.sdnlab.com/3679.html，http://www.sdnlab.com/3166.html


安装依赖：
```
sudo apt update
sudo apt install -y build-essential fakeroot debhelper autoconf automake libssl-dev pkg-config bzip2 openssl python-all procps python-qt4 python-zope.interface python-twisted-conch
```

构建Debian（deb）安装包：
```
fakeroot debian/rules binary
```

第一次：
```
$ ./boot.sh
$ ./configure --with-linux=/lib/modules/$(uname -r)/build
```

重新编译、启动：（首先要kill所有ovs相关进程）
```
sudo ps -ef | grep ovs
sudo kill 12639 12640 12655 12656
sudo ps -ef | grep ovs
```
```
sudo make
sudo make install
sudo rm -r /usr/local/etc/openvswitch/
sudo mkdir -p /usr/local/etc/openvswitch
sudo ovsdb-tool create /usr/local/etc/openvswitch/conf.db vswitchd/vswitch.ovsschema
sudo ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock --remote=db:Open_vSwitch,Open_vSwitch,manager_options --pidfile --detach --log-file
sudo ovs-vsctl --no-wait init
sudo ovs-vswitchd --pidfile --detach --log-file
sudo /usr/local/share/openvswitch/scripts/ovs-ctl restart
```
