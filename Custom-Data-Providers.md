## Indexing something that is not a Doctrine entity

By default every index is backed by Doctrine: the bundle registers an `OrmEntityProvider` for it, which is what loads objects for `meilisearch:import` and reloads them when a document is searched or re-indexed.

A data provider is the seam where that assumption lives. Replace it and the index can hold anything - an API response, a CSV, a MongoDB collection, objects built in PHP.

## Configuration

Two per-index options, and they go together:

```yaml
meilisearch:
    indices:
        -   name: actors
            class: App\Model\Actor
            type: custom
            data_provider: App\Search\ActorDataProvider
```

| Option | Default | Meaning |
|---|---|---|
| `type` | `orm` | `orm` or `custom`. `custom` means the bundle registers no Doctrine provider for this index. |
| `data_provider` | `null` | Service id of your `DataProviderInterface`. **Mandatory when `type: custom`** - the configuration refuses to compile otherwise. |
| `id_normalizer` | `meilisearch.identifier.default_id_normalizer` | Service turning an identifier array into one Meilisearch primary key value, and back. |
| `primary_key` | `objectID` | The document field holding that value. |

The service you name is tagged automatically, so no `tags:` entry is needed. Naming a service that does not exist fails at compile time with the index names that referenced it.

The class in `class:` does not have to be a Doctrine entity, or managed by anything. It is the type `search()` returns and the key the bundle files the index under.

## The interface

`Meilisearch\Bundle\DataProvider\DataProviderInterface` has six methods:

| Method | Called when | Must return |
|---|---|---|
| `provide(int $limit, int $offset)` | `meilisearch:import` walks the source, one page at a time | up to `$limit` objects, or fewer at the end - a short page ends the import |
| `loadByIdentifiers(array $identifiers)` | a search result is hydrated, and the async handler re-indexes | the live objects for those keys, in any order |
| `getIdentifierValues(object $object)` | the bundle needs the identity of an object it holds | a non-empty `['field' => value]` map |
| `normalizeIdentifiers(array $identifiers)` | that map has to become one document key | `string` or `int` |
| `denormalizeIdentifier(string $identifier)` | a document key has to become that map again | the `['field' => value]` map |
| `cleanup()` | after each import batch | nothing - the hook for releasing memory, e.g. clearing an object manager |

Mind which shape each one speaks. `getIdentifierValues()` and `denormalizeIdentifier()` deal in the `['field' => value]` map; `normalizeIdentifiers()` turns that map into the one value written to the document; and **`loadByIdentifiers()` receives a flat list of those normalized values**, not a map - they are read straight off the documents Meilisearch returned.

`normalizeIdentifiers()` and `denormalizeIdentifier()` are a pair and must round-trip, which is what lets `loadByIdentifiers()` recover a composite identifier. Delegate both to the injected `IdNormalizerInterface` unless you have a reason not to: the default passes a single identifier through unchanged, and encodes a composite one as url-safe base64 of its JSON, sorted by key.

## Example

```php
namespace App\Search;

use App\Model\Actor;
use Meilisearch\Bundle\DataProvider\DataProviderInterface;
use Meilisearch\Bundle\Identifier\IdNormalizerInterface;

/**
 * @implements DataProviderInterface<Actor>
 */
final class ActorDataProvider implements DataProviderInterface
{
    public function __construct(
        private readonly ActorApiClient $api,
        private readonly IdNormalizerInterface $idNormalizer,
    ) {
    }

    public function provide(int $limit, int $offset): array
    {
        return $this->api->list($limit, $offset);
    }

    public function loadByIdentifiers(array $identifiers): iterable
    {
        // A list of the values normalizeIdentifiers() produced, read off the documents.
        return $this->api->findByIds($identifiers);
    }

    public function getIdentifierValues(object $object): array
    {
        \assert($object instanceof Actor);

        return ['id' => $object->id];
    }

    public function normalizeIdentifiers(array $identifiers): string|int
    {
        return $this->idNormalizer->normalize($identifiers);
    }

    public function denormalizeIdentifier(string $identifier): array
    {
        return $this->idNormalizer->denormalize($identifier);
    }

    public function cleanup(): void
    {
    }
}
```

Everything else works as it does for an entity: `Actor` is normalized by the serializer (see [Configure Searchable Data](configure-searchable-data)), `meilisearch:import` fills the index, and `search(Actor::class, 'nicholson')` returns `Actor` objects.

## What you give up

There are no Doctrine lifecycle events, so nothing re-indexes a change on its own. Keep the index current by:

- calling `$searchManager->index($object)` and `$searchManager->remove($object)` where the object changes;
- or dispatching the messages yourself - see [Asynchronous indexing with Symfony Messenger](asynchronous-indexing-with-symfony-Messenger);
- or re-importing on a schedule with `meilisearch:import --indices actors`.
