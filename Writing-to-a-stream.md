Connecting to EventStore
------------------------
```php
use EventStore\EventStore;
use EventStore\WritableEvent;
use EventStore\WritableEventColection;

$es = new EventStore('http://127.0.0.1:2113/');
```

Writing a single event
----------------------

```php
$event = WritableEvent::newInstance('SomethingHappened', ['foo' => 'bar']);
$es->writeToStream('StreamName', $event);
```

Writing an array of events
--------------------------

```php
$events = new WritableEventCollection([
    WritableEvent::newInstance('SomethingHappened', ['foo' => 'bar']),
    WritableEvent::newInstance('SomethingElseHappened', ['fizz' => 'buzz']),
]);
$es->writeToStream('StreamName', $events);
```

Optimistic locking
------------------

```php
$event = WritableEvent::newInstance('SomethingHappened', ['foo' => 'bar']);
$expectedVersion = 42;
$es->writeToStream('StreamName', $event, $expectedVersion);
```
