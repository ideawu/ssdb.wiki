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

All methods(except *exists) returns false on error, so one should use Identical Equal(```if($ret === false)```) to test the return value.

### Basic APIs

```php
// key-value
function set($key, $val);
function get($key);
function del($key);
// map(hashmap)
function hset($name, $key, $val);
function hget($name, $key);
function hdel($name, $key);
// zset
function zset($name, $key, $score);
function zget($name, $key);
function zdel($name, $key);
```

### List items in KV, hashmap, zset

```php
// key-value
function scan($key_start, $key_end, $limit);
function rscan($key_start, $key_end, $limit);
// map(hashmap)
function hscan($name, $key_start, $key_end, $limit);
function hrscan($name, $key_start, $key_end, $limit);
// zset
function zscan($name, $key_start, $score_start, $score_end, $limit);
function zrscan($name, $key_start, $score_start, $score_end, $limit);
```

You can simply set

```php
$key_start='': the minimum key
$key_end='': the maximum key
$score_start='': the minimum score
$score_end='': the maximum score
```

### List KVs, maps(hashmaps) and zsets
```php
function keys($key_start, $key_end, $limit);
function hlist($name_start, $name_end, $limit);
function zlist($name_start, $name_end, $limit);
```

### Other APIs

```php
function incr($key, $val);
function decr($key, $val);
function exists($key);

// for those applications migrated from Redis
function zadd($name, $score, $key);
function zexists($name, $key);
function zkeys($name, $key_start, $score_start, $score_end, $limit);
function zincr($name, $key, $score);
function zdecr($name, $key, $score);
function zsize($name);

function hexists($name, $key);
function hkeys($name, $key_start, $key_end, $limit);
function hincr($name, $key, $val);
function hdecr($name, $key, $val);
function hsize($name);

function multi_set($kvs=array());
function multi_get($args=array());
function multi_del($keys=array());
function multi_exists($keys=array());
function multi_hexists($name, $keys=array());
function multi_zexists($name, $keys=array());
function multi_hsize($keys=array());
function multi_zsize($keys=array());
function multi_hget($name, $keys=array());
function multi_zget($name, $keys=array());
function multi_hdel($name, $keys=array());
function multi_zdel($name, $keys=array());
function multi_hset($name, $kvs=array());
function multi_zset($name, $keys=array());
```

