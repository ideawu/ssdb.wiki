# SSDB PHP client API documentation

## Quick Start

```php
<?php
require_once('SSDB.php');
$ssdb = new SSDB('127.0.0.1', 8888);
$resp = $ssdb->set('key', '123');
$resp = $ssdb->get('key');
if($resp->ok()){
        echo $resp->data; // output: 123
}else if($resp->not_found()){
        echo 'not found';
}else{
        echo 'error';
}
```

## API

```php
<?php
class SSDB_Response{
        public $code;
        public $data = null;
        public $message; // error message

        function ok();
        function not_found();
}

class SSDB{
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
	function multi_zget($name, $keys=array());
	function multi_hdel($name, $keys=array());
	function multi_zdel($name, $keys=array());
	function multi_hset($name, $kvs=array());
	function multi_zset($name, $kvs=array());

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
	function zget($name, $item);
	function zexists($key);
	function zdel($name, $item);
	function zscan($name, $key_start, $score_start, $score_end, $limit);
	function zrscan($name, $key_start, $score_start, $score_end, $limit);
	function zkeys($name, $key_start, $score_start, $score_end, $limit);
	function zincr($name, $item, $score);
	function zdecr($name, $item, $score);
	function zsize($name);
	function zlist($name_start, $name_end, $limit);

	function hset($name, $key, $val);
	function hget($name, $key);
	function hexists($key);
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

