This bundle allows you to configure each index as simply as possible.

## Configure Settings

Indices settings configuration is located in the same file `config/packages/meilisearch.yaml` when you configure your search indices:

```yaml
meilisearch:
    indices:
        -   name: posts
            class: App\Entity\Post
            settings:
                stopWords: ['the', 'a', 'an']
                searchableAttributes: ['genres', 'publishedAt']
```

> For all available settings, check [this page](https://www.meilisearch.com/docs/reference/api/settings) which describes all the settings available in Meilisearch and how to configure them.

## The settings keys are typed

The `settings` node is not a free-form array. Each key the bundle knows is declared with its own type, so
a misspelled key or a wrong type is a configuration error at container build - you hear about it when the
cache warms, not as a rejected request against the engine at import time.

What that means day to day:

- `stopWords`, `dictionary`, `displayedAttributes`, `searchableAttributes` and the other scalar lists take
  lists of strings; `distinctAttribute` takes one string; `faceting.maxValuesPerFacet` takes a
  non-negative integer; `facetSearch` takes a boolean.
- A scalar list entry may name a service instead of a literal, so a list can be built in PHP rather than
  written out in YAML.
- `embedders` is the exception and is passed through exactly as you write it, because its shape is
  open-ended and versioned by the engine rather than by this bundle.

A key Meilisearch supports but this bundle has not declared is rejected rather than forwarded, so an
engine setting newer than your installed bundle version needs a bundle upgrade.

## Update Settings

To push settings and nothing else, without touching the documents:

```sh
php bin/console meilisearch:update-settings
```

> This command declares no `meili:` alias, and that is the shape to copy rather than a gap. It was
> added after [#280](https://github.com/meilisearch/meilisearch-symfony/issues/280) renamed the
> commands to the `meilisearch:` prefix, so there was no earlier name for an alias to keep working.

Settings are also pushed as part of creating indexes or importing documents.
If you need to be explicit, you can provide the `--update-settings` option.

```sh
php bin/console meilisearch:import --update-settings
```


If you want to skip settings update provide `--no-update-settings` option.

```sh
php bin/console meilisearch:import --no-update-settings
```




## Reacting to a settings update

Each setting pushed to an index dispatches a `Meilisearch\Bundle\Event\SettingsUpdatedEvent`, carrying the class, the index name and the name of the setting:

```php
use Meilisearch\Bundle\Event\SettingsUpdatedEvent;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener]
final class SettingsUpdateListener
{
    public function __invoke(SettingsUpdatedEvent $event): void
    {
        // $event->getClass(), $event->getIndex(), $event->getSetting()
    }
}
```

One event per setting, not one per index: pushing `stopWords` and `filterableAttributes` to the same index dispatches two. The bundle's own console output is written by a listener on this event.
