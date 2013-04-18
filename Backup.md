The tool ssdb-dump is for backup data from a SSDB instance.

## Export

```
./tools/ssdb-dump 127.0.0.1 8888 ./backup_dir
```

backup_dir must not exists, it will be created by ssdb-dump. And there are two folders in it, a `data` folder contains data, and an empty folder `meta`.

## Import

Copy the folder backup_dir to your server, you may want to rename it. Update your ssdb.conf, point work_dir to you backup_dir, then restart ssdb-server.