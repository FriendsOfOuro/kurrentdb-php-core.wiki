```php
use EventStore\EventStore;
use EventStore\StreamDeletion;

$es = new EventStore('http://127.0.0.1:2113');

// soft delete
$es->deleteStream('StreamName', StreamDeletion::SOFT());

// hard delete
$es->deleteStream('StreamName', StreamDeletion::HARD());
```

Differences between soft and hard delete
----------------------------------------
After a soft delete you will be allowed to recreate the stream by posting new events (version number will be counted like if the stream wasn't deleted but old events are lost).

After an hard delete instead any attempt to access the stream (either read or write) will result in a ```410 gone``` response