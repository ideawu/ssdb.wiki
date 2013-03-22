# SSDB Replication Hirarchy

## Master-Slave

![1](https://a248.e.akamai.net/camo.github.com/fc0c35e046f4c9b22e009615d819efaee7f61647/687474703a2f2f7777772e6964656177752e6e65742f746573742f312e706e67)

Master Config:
```
server:
	ip: 127.0.0.1
	port: 8888
replication:
```

Slave Config:
```
server:
	ip: 127.0.0.1
	port: 8889
replication:
	slaveof:
		ip: 127.0.0.1
		port: 8888
```

## Master-Master

![2](http://www.ideawu.net/test/2.png)

Master Config:
```
server:
	ip: 127.0.0.1
	port: 8888
replication:
	slaveof:
		type: mirror
		ip: 127.0.0.1
		port: 8889
```

Master2 Config:
```
server:
	ip: 127.0.0.1
	port: 8889
replication:
	slaveof:
		type: mirror
		ip: 127.0.0.1
		port: 8888
```

## Mixed

![3](http://www.ideawu.net/test/3.png)

Slave Config:
```
server:
	ip: 127.0.0.1
	port: 8890
replication:
	slaveof:
		ip: 127.0.0.1
		# or 8889
		port: 8888
```