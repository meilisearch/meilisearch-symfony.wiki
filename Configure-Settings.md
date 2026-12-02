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

## Update Settings

To push settings and nothing else, without touching the documents:

```sh
php bin/console meilisearch:update-settings
```

> **This command has no `meili:` alias.** Every other command in the bundle declares one -
> `meili:import`, `meili:create`, `meili:clear`, `meili:delete`, `meili:stats`, `meili:compact` -
> and this one does not, so `meili:update-settings` is "command not found".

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
