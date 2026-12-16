## What an Aggregator is

An Aggregator is one class standing in for several entity classes in a single index. You configure the index with the aggregator, and every entity it lists is written into it.

It is the third way to put several classes in one index, next to the two on [Index Configuration](index-configuration) - repeating `name:`, and letting a subclass share its parent's index. Which one to reach for:

| | Use when |
|---|---|
| Repeat `name:` with a different `class:` | The classes are unrelated and each needs its own `index_if`, serializer groups or settings. |
| A subclass shares its parent's index | The classes already share a parent, and you want every subclass in without listing them. |
| An Aggregator | The classes are unrelated and you want one place that names them, one `index_if` and one set of serializer groups for all of them. |

## Declaring one

Extend `Meilisearch\Bundle\Entity\Aggregator` and list the classes:

```php
namespace App\Search;

use App\Entity\Post;
use App\Entity\Tag;
use Meilisearch\Bundle\Entity\Aggregator;

final class ContentAggregator extends Aggregator
{
    public static function getEntities(): array
    {
        return [Post::class, Tag::class];
    }
}
```

Then point the index at the aggregator rather than at the entities:

```yaml
meilisearch:
    indices:
        -   name: content
            class: App\Search\ContentAggregator
```

`getEntities()` is the only method you have to write. `Meilisearch\Bundle\Document\Aggregator` is the same class under another name, for an ODM document.

## What gets written

Persisting or updating a `Post` or a `Tag` writes it into `content`. The bundle wraps the entity in the aggregator and normalizes that, so the document is the entity's own normalized fields plus the primary key:

```json
{ "objectID": "12", "id": 12, "title": "...", "content": "..." }
```

The key field is the index's `primary_key`, `objectID` by default.

Two consequences worth knowing before you choose this:

- **One identifier only.** An entity whose primary key has more than one field throws `InvalidEntityForAggregator`.
- **The key is the entity's own id, unqualified.** A `Post` with id 12 and a `Tag` with id 12 are the same document to Meilisearch, and whichever is written second replaces the first. Give the classes disjoint keys, or use a different `primary_key` your normalization fills with something unique.

An `index_if` on the index is evaluated against the aggregator, not the entity, so a method on the aggregator decides for every class at once.

## Reading the index back

`count()`, `rawSearch()` and `search()` all take the aggregator class:

```php
$searchManager->count(ContentAggregator::class, 'symfony');
$searchManager->rawSearch(ContentAggregator::class, 'symfony');
$searchManager->search(ContentAggregator::class, 'symfony');
```

`search()` gives you back **the aggregated entities, not the aggregator**. A `ContentAggregator` wrapping
`Post` and `Tag` yields `Post` and `Tag` objects, mixed in the order the engine returned them: each hit is
loaded through the data provider of the class it stands for, because an aggregator index registers a
provider per aggregated class and none for the wrapper itself.

The `Aggregator` class is a write-side normalization wrapper. Nothing reconstructs one on read, so there is
no mode in which `search()` hands you the aggregator.

Two things to know:

- An aggregator writes the bare entity identifier as the `objectID`, so it does not namespace documents by
  class: a `Post` and a `Tag` with the same id are **one** document to Meilisearch, and the order of
  `getEntities()` decides which class claims a hit.
- An index that declares its own `data_provider` has it registered for the wrapper class, and that
  configuration keeps the single lookup.
