[Original notes on table format](https://github.com/google/leveldb/blob/master/doc/table_format.md)

LevelDB stor data in stored table files in levels 0..max-level. Each level increase the table file size by a factor of 10.

## Table file format



