```php
use EventStore\EventStore;
use EventStore\WritableEvent;

$es = new EventStore('http://127.0.0.1:2113/');
$event = WritableEvent::newInstance('SomethingHappened', ['foo' => 'bar']);
$expectedVersion = 42;
$es->writeToStream('StreamName', $event, $expectedVersion);
```