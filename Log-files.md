LevelDB stores data in a log-file that can be persisted. The filename extension for these files are `.log` and there can only be one active log-file at a time. A link to the current log file is stored in the manifest.

## Structure

A log file contain x number of blocks with a fixed size (32KB) and _optionally_ ends with a trailer. The actual user-content is sliced into framgents and fitted in one or several of these blocks. To facilitate this, each framgent has a type.
