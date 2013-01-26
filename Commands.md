# Key-Value Data Type

## set key val

Set the value of a key.

## incr key val

Increment the integer value of a key by the number of val.

## decr key val

Decrement the integer value of a key by the number of val.

## get key

Get the value of a key.

## del key

Delete a key.

## scan key_start key_end limit

Scan over all Key-Value pairs, which keys are greater than key_start(not included) and less than key_end(not included), returns at more limit pairs.

## rscan

Reverse scan

## keys key_start key_end limit

Scan over all Key-Value keys, which keys are greater than key_start(not included) and less than key_end(not included), returns at more limit pairs.


# Hashmap Data Type

Hashmap's keys are arranged in sorted order.

## hsize name

Return the size of a hashmap

## hset name key val

Set the value of a key in a hashmap.

## hincr name key val

Increment the integer value of a key in a hashmap by the number of val.

## hdecr name key val

Decrement the integer value of a key in a hashmap by the number of val.

## hget name key

Get the value of a key in a hashmap.

## hdel name key

Delete a key in a hashmap.

## hscan name key_start key_end limit

Scan over all Key-Value pairs, which keys are greater than key_start(not included) and less than key_end(not included), returns at more limit pairs.

## hrscan

Reverse hashmap scan

## hkeys name key_start key_end limit

Scan over all Key-Value keys, which keys are greater than key_start(not included) and less than key_end(not included), returns at more limit pairs.

## hlist name_start name_size limit

List hashmap names.

# Zset Data Type

## zsize name

Return the size of a zset

## zset name key val

Set the value of a key in a zset.

## zincr name key val

Increment the integer value of a key in a zset by the number of val.

## zdecr name key val

Decrement the integer value of a key in a zset by the number of val.

## zget name key

Get the value of a key in a zset.

## zdel name key

Delete a key in a zset.

## zscan name item score_start score_end limit

Scan over zset items with score greater than score_start(not included) and less than score_end(not included), returns at more limit item:score pairs. If item has a score of score_start, it is not returned.

## zrscan

Reverse zset scan

## zkeys name key score_start score_end limit

Scan over zset items with score greater than score_start(not included) and less than score_end(not included), returns at more limit items. If item has a score of score_start, it is not returned.

## zlist name_start name_size limit

List zset names.
