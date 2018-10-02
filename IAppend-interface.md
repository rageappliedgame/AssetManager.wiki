The IAppend interface as used by the Tracker to append text to files.

It is an alternative for IDataArchive which is intended to move existing files out of the way (by for example renaming or uploading them). IAppend might result in peaks in memory usage for operating systems not supporting appending files.

TODO