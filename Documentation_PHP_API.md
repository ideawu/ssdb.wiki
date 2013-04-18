# SSDB PHP client API documentation

## Quick Start

```php
<?php
require_once('SSDB.php');
$ssdb = new SimpleSSDB('127.0.0.1', 8888);
$resp = $ssdb->set('key', '123');
$resp = $ssdb->get('key');
echo $resp; // output: 123

// batch execution
$ret = $ssdb->batch()
	->set('key', '123')
	->get('key')
	->exec();
var_dump($ret);
```

## API

```php
<?php
class SimpleSSDB{
        function __construct($host, $port, $timeout_ms=200);
        function close();

	function multi_set($kvs=array());
	function multi_get($args=array());
	function multi_del($keys=array());
	function multi_exists($keys=array());
	function multi_hexists($keys=array());
	function multi_zexists($keys=array());
	function multi_hsize($keys=array());
	function multi_zsize($keys=array());
	function multi_hget($name, $keys=array());
	function multi_zget($name, $items=array());
	function multi_hdel($name, $keys=array());
	function multi_zdel($name, $items=array());
	function multi_hset($name, $kvs=array());
	function multi_zset($name, $items=array());

	function set($key, $val);
	function incr($key, $val);
	function decr($key, $val);
	function exists($key);
	function get($key);
	function del($key);
	function scan($key_start, $key_end, $limit);
	function rscan($key_start, $key_end, $limit);
	function keys($key_start, $key_end, $limit);

	function zset($name, $item, $score);
	// for those applications migrated from Redis
	function zadd($name, $score, $item);
	function zget($name, $item);
	function zexists($name);
	function zdel($name, $item);
	function zscan($name, $item_start, $score_start, $score_end, $limit);
	function zrscan($name, $item_start, $score_start, $score_end, $limit);
	function zkeys($name, $item_start, $score_start, $score_end, $limit);
	function zincr($name, $item, $score);
	function zdecr($name, $item, $score);
	function zsize($name);
	function zlist($name_start, $name_end, $limit);

	function hset($name, $key, $val);
	function hget($name, $key);
	function hexists($name);
	function hdel($name, $key);
	function hscan($name, $key_start, $key_end, $limit);
	function hrscan($name, $key_start, $key_end, $limit);
	function hkeys($name, $key_start, $key_end, $limit);
	function hincr($name, $key, $val);
	function hdecr($name, $key, $val);
	function hsize($name);
	function hlist($name_start, $name_end, $limit);
}
```

