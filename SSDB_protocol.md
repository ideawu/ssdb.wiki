SSDB network protocol

# Packet

```
Packet := Block+ '\n'
Block := Size Data
Size := literal_integer '\n'
Data := size_bytes_of_data '\n'
```

## Request

```
Request := Cmd Blocks*
Cmd := 'get' | 'set' | ...
```

# Response

```
Response := Status Block*
Status := 'ok' | ErrorStatus
ErrorStatus := 'fail' | 'not_found' | 'out_of_range' | 'server_error' | 'client_error'
ErrorResponse := ErrorStatus ErrorMessage?
```

Empty keys have special meanings in different circuments.

# Example

```
3
get
3
key

2
ok
3
val
 
```

## kv

```
set key val
ok

get key
ok val

scan key_start key_end limit
ok val*

rscan key_start key_end limit
ok val*
```

## zset

```
zset name item score
ok

zget name item
ok score

zscan name item score_start score_end limit
ok (item score)*

zrscan name item score_start score_end limit
ok (item score)*
```

## hash

```
hset name key val
ok

hget name key
ok val

hscan name key_start key_end limit
ok val*

hrscan name key_start key_end limit
ok val*
```
