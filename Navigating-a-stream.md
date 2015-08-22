To navigate a stream forward

```php
use EventStore\EventStore;

$es = new EventStore('http://127.0.0.1:2113');
$iterator = $es->forwardStreamFeedIterator('StreamName');

foreach ($iterator as $entryWithEvent) {
    $entry = $entryWithEvent->getEntry();
    $event = $entryWithEvent->getEvent();
}
```

To navigate a stream backward

```php
use EventStore\EventStore;

$es = new EventStore('http://127.0.0.1:2113');
$iterator = $es->backwardStreamFeedIterator('StreamName');

foreach ($iterator as $entryWithEvent) {
    $entry = $entryWithEvent->getEntry();
    $event = $entryWithEvent->getEvent();
}
```
