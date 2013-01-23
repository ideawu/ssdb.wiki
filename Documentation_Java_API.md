# SSDB Java client API documentation

## Quick Start

```java
SSDB ssdb = new SSDB("127.0.0.1", 8888);
ssdb.set("a", "123");
byte[] val = ssdb.get("a");
```

## API

http://www.ideawu.com/ssdb/java-doc/