# SSDB Replication Hirarchy

## Master-Slave(Stable)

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

## Master-Master(Beta)

![2](https://a248.e.akamai.net/camo.github.com/8136a7c5b7c95568764260914ae4913d19256851/687474703a2f2f7777772e6964656177752e6e65742f746573742f322e706e67)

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

### More than 2 masters

Each ssdb instance must be configured as slave of ALL other instances.

## Master-Master-Slave(Beta)

![3](https://a248.e.akamai.net/camo.github.com/94f3e4a0e0657c34908d4a8f245b9d894b4741d4/687474703a2f2f7777772e6964656177752e6e65742f746573742f332e706e67)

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