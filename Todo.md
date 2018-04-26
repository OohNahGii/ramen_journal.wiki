* Redis integration, ie. cache support (DONE)
* For now just have /entries endpoint return all list entries (DONE)
* 'image' to have its own db (id, entry_id, image_type, image_url) (DONE)
* 'notes' to be returned in array format (DONE)
* Return formatted date (DONE)
* Split up Entries vs MockEntries (DONE)

* Construct full URL for 'image' field before returning
* Handle timeouts and dropped connections to db/cache
* More robust error handling
* Thread pooling for db
* Basic logger with log levels (debug/error/info)