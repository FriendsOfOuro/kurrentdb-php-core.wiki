To navigate a stream forward

```php
use EventStore\EventStore;
use EventStore\StreamFeed\LinkRelation;

$es = new EventStore('http://127.0.0.1:2113');

$feed = $es->openStreamFeed('StreamName');

$startingRel = LinkRelation::LAST();
$navigatingRel = LinkRelation::PREVIOUS();

if ($feed->hasLink($startingRel)) {
    $feed = $es->navigateStreamFeed($feed, $startingRel);
}

do {
    foreach ($feed->getEntries() as $entry) {
        $event = $es->readEvent($entry->getEventUrl());
        $type = $entry->getType();
    }
} while (null !== ($feed = $es->navigateStreamFeed($feed, $navigatingRel)));

```

To navigate a stream backward

```php
use EventStore\EventStore;
use EventStore\StreamFeed\LinkRelation;

$es = new EventStore('http://127.0.0.1:2113');

$feed = $es->openStreamFeed('StreamName');

$startingRel = LinkRelation::FIRST();
$navigatingRel = LinkRelation::NEXT();

if ($feed->hasLink($startingRel)) {
    $feed = $es->navigateStreamFeed($feed, $startingRel);
}

do {
    foreach ($feed->getEntries() as $entry) {
        $event = $es->readEvent($entry->getEventUrl());
        $type = $entry->getType();
    }
} while (null !== ($feed = $es->navigateStreamFeed($feed, $navigatingRel)));

```
