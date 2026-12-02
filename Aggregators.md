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

`count()` and `rawSearch()` take the aggregator class and work as usual:

```php
$searchManager->count(ContentAggregator::class, 'symfony');
$searchManager->rawSearch(ContentAggregator::class, 'symfony');
```

`search()` does not. It hydrates its hits through the data provider registered for the searched class, and an aggregator index registers one per *aggregated* class rather than one for the aggregator itself, so the call ends in:

```
Meilisearch\Bundle\Exception\DataProviderNotFoundException:
Data provider for index "content" and class "App\Search\ContentAggregator" was not found.
```

So use `rawSearch()` and load what you need from the documents, or search the entity classes in their own indices. If you want objects back from one query, repeating `name:` is the approach that gives you them.
