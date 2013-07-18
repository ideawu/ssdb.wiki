```shell
#!/bin/sh

case "$1" in 
	'start')
		/usr/local/ssdb/ssdb-server -d /usr/local/ssdb/ssdb.conf
		echo "ssdb started."
		;;      
	'stop') 
		kill `cat /usr/local/ssdb/var/ssdb.pid`
		echo "ssdb stopped."
		;;      
	'restart')
		kill `cat /usr/local/ssdb/var/ssdb.pid`
		echo "ssdb stopped."
		sleep 0.5
		/usr/local/ssdb/ssdb-server -d /usr/local/ssdb/ssdb.conf
		echo "ssdb started."
		;;      
	*)
		echo "Usage: $0 {start|stop|restart}"
		exit 1  
	;;      
esac
```

Save codes above into a /etc/init.d/ssdb.sh, then

```shell
$ chmod ugo+x /etc/init.d/ssdb.sh
```

Now, SSDB will start on system startup, and stop on system shutdown.