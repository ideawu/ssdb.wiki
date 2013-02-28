Collection data can be store in hashmap and zset, both data types are paginable and iterable.

# Goal

To store a list of books in SSDB.

# Store in hashmap

## Save
```php
$book = array('id'=>'10001', 'title'=>'Honglou Meng', 'author'=>'CaoXueqin', 'pub_year'=>'1784');
$ssdb->hset('books', $book['id'], json_encode($book));
```

## Pagination

```php
// list 10 books after "Honglou Meng"
$books = $ssdb->hscan('books', '10001', '', 10);
```

## Weakness

Books could only be sorted in one way - by `id`.

# Store in zset

Storing list data in one or more zsets, the list could be sorted in one or more dimensions.

## Save
```php
$book = array('id'=>'10001', 'title'=>'Honglou Meng', 'author'=>'CaoXueqin', 'pub_year'=>'1784');
$book_str = json_encode($book);
$book_key = "book|" . $book['id']; // the id of book entity
$ssdb->set($book_key, json_encode($book));
$ssdb->zset('books_sorted_by_id', $book_key, intval($book['id']));
$ssdb->zset('books_sorted_by_pub_year', $book_key, intval($book['pub_year']));
```

## Pagination

```php
// list 10 books that published after year 1784
$book_keys = $ssdb->zscan('books_sorted_by_pub_year', '', '1784', '', 10);
$books = $ssdb->multi_get($book_keys);
```
