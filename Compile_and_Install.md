```shell
$ wget --no-check-certificate https://github.com/ideawu/ssdb/archive/master.zip
$ unzip master
$ cd ssdb-master
$ make

# start master
$ ./ssdb-server ssdb.conf

# or start as daemon
$ ./ssdb-server -d ssdb.conf

# start slave
$ ./ssdb-server ssdb_slave.conf

# ssdb command line
$ ./tools/ssdb-cli

# stop ssdb-server
$ kill `cat ./var/ssdb.pid`
```

### Install in /usr/local/ssdb

```
sudo make install
```

### Install in a directory other than /usr/local/ssdb

```
make install PREFIX=/your_direcotry
```

### [Start and Stop SSDB on system start/stop](https://github.com/ideawu/ssdb/wiki/Start_Stop_Script)