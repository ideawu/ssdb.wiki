```shell
#!/bin/sh

ssdb_dir=/usr/local/ssdb
work_dir=/usr/local/ssdb/var

case "$1" in 
	'start')
		kill `cat ${work_dir}/ssdb.pid`
		echo "ssdb stopped."
		sleep 0.5
		rm -f ${work_dir}/ssdb.pid
		${ssdb_dir}/ssdb-server -d ${ssdb_dir}/ssdb.conf
		echo "ssdb started."
		;;      
	'stop') 
		kill `cat ${work_dir}/ssdb.pid`
		echo "ssdb stopped."
		sleep 0.5
		rm -f ${work_dir}/ssdb.pid
		;;      
	'restart')
		kill `cat ${work_dir}/ssdb.pid`
		echo "ssdb stopped."
		sleep 0.5
		rm -f ${work_dir}/ssdb.pid
		${ssdb_dir}/ssdb-server -d ${ssdb_dir}/ssdb.conf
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