SSDB network protocol

# Packet

```
Packet := Block+ '\n'
Block := Size '\n' Data '\n'
Size := literal_integer
Data := size_bytes_of_data
```

## Request

```
Request := Cmd Blocks*
Cmd := Block
```

# Response

```
Response := Status Block*
Status := Block
```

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
