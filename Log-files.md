[Original notes on log file format](https://github.com/google/leveldb/blob/master/doc/log_format.md)

LevelDB stores data in a log-file that can be persisted. The filename extension for these files are `.log` and there can only be one active log-file at a time. A link to the current log file is stored in the manifest. Manifest files themselves also use the log records structure.

## Blocks and records

A log file contain x number of blocks with a fixed size (32KB) and _optionally_ ends with a trailer (padding with zero bytes). The actual user-content is sliced into framgents (records) and fitted in one or several of these blocks. To facilitate this, each record has a type. The following types exist for records

    FULL == 1
    FIRST == 2 
    MIDDLE == 3
    LAST == 4

## User data

The user data structured span multiple records (fragments). For actual log files (not manifest) the user content is organzied as batches of operations in the following format

    batch :=
        sequence number: uint64
        operations count: uint16
        operations*
    operation :=
        record type: uint8 // One of PUT, DELETE
        key lenght: varint64
        key: uint8[key lenght]
        data lenght: varint64 // Only if PUT
        data: uint8[data lenght] // Only if PUT

MiNET LevelDB will cache user data in this format in the current "mem table".
