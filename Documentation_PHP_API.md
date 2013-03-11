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
        # kv
        function set($key, $val);
        function incr($key, $val);
        function decr($key, $val);
        function get($key);
        function del($key);
        function scan($key_start, $key_end, $limit);
        function rscan($key_start, $key_end, $limit);
        function keys($key_start, $key_end, $limit);
	function multi_set($pairs=array()){
	function multi_get($keys=array()){
	function multi_del($keys=array()){

        # zset
        function zset($name, $item, $score);
        function zget($name, $item);
        function zdel($name, $item);
        function zsize($name);
        function zscan($name, $key_start, $score_start, $score_end, $limit);
        function zrscan($name, $key_start, $score_start, $score_end, $limit);
        function zkeys($name, $key_start, $score_start, $score_end, $limit);
        function zlist($name_start, $name_end, $limit);
        function zincr($name, $item, $score);
        function zdecr($name, $item, $score);

        # hashmap
        function hset($name, $key, $val);
        function hget($name, $key);
        function hdel($name, $key);
        function hsize($name);
        function hscan($name, $key_start, $key_end, $limit);
        function hrscan($name, $key_start, $key_end, $limit);
        function hkeys($name, $key_start, $key_end, $limit);
        function hlist($name_start, $name_end, $limit);
        function hincr($name, $key, $val);
        function hdecr($name, $key, $val);
}
```

