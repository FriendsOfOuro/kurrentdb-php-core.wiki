```php
use EventStore\EventStore;

$es = new EventStore('http://127.0.0.1:2113/');

$feed = $es->openStreamFeed('StreamName');

foreach ($feed->getEntries() as $entry) {
    $event = $es->readEvent($entry->getEventUrl());
}
```

To be continued
