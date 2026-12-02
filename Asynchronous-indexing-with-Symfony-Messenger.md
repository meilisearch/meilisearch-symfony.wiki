## Asynchronous indexing with Symfony Messenger

By default, every persisted, updated or removed entity is indexed **synchronously** inside the request: the bundle performs one blocking Meilisearch HTTP call per entity.

Indexing can be delegated to [Symfony Messenger](https://symfony.com/doc/current/messenger.html) instead, the same way Symfony Mailer makes email delivery asynchronous: it is **opt-in** and controlled purely by message routing. Nothing changes unless you enable it.

## Enabling it

Install the component:

```sh
composer require symfony/messenger
```

Enable the integration:

```yaml
# config/packages/meilisearch.yaml
meilisearch:
    messenger:
        enabled: true
        # bus: messenger.bus.default # optional: a specific bus service id
```

When enabled, the synchronous Doctrine subscriber is replaced by an asynchronous one, listening to the same `doctrineSubscribedEvents`. It buffers the changes of each `flush()` per object manager and, once the flush succeeds, dispatches at most two messages:

- `Meilisearch\Bundle\Messenger\IndexSearchablesMessage`: objects to (re)index. The handler reloads them through the data provider of their index, so it works with Doctrine and with custom data providers. An object that belongs to several indices is reloaded through the first configured one and then indexed into all of them.
- `Meilisearch\Bundle\Messenger\RemoveDocumentsMessage`: documents to delete, addressed by their id. The ids are resolved while the entity still exists, and the removal is only dispatched once the entity has actually been deleted. The deleted entity is never reloaded, which avoids the "entity not found" error described in [#62](https://github.com/meilisearch/meilisearch-symfony/issues/62).

Both handlers work in chunks of the configured `batchSize`.

## Processing the messages asynchronously

By default both messages are handled synchronously: nothing runs in the background yet. To process them out of the request, route them to an async transport and run a consumer:

```yaml
# config/packages/messenger.yaml
framework:
    messenger:
        transports:
            async: '%env(MESSENGER_TRANSPORT_DSN)%'
        routing:
            'Meilisearch\Bundle\Messenger\IndexSearchablesMessage': async
            'Meilisearch\Bundle\Messenger\RemoveDocumentsMessage': async
```

```sh
php bin/console messenger:consume async
```

Only the routed messages become asynchronous; anything left unrouted keeps running in-process.

## Flushing inside a transaction

The messages are dispatched once Doctrine's `flush()` succeeds. If you flush inside your own transaction (`EntityManager::wrapInTransaction()` or an explicit `beginTransaction()`), they are dispatched before that transaction commits:

- a worker may handle the index message before the changes are visible. It then cannot load the objects, and logs their identifiers as a warning instead of indexing them;
- a rollback does not withdraw an already dispatched message.

To tie the messages to your transaction, use the [Doctrine transport](https://symfony.com/doc/current/messenger.html#doctrine-transport) on the same database connection: the messages are then stored as part of the transaction, and only become visible to the worker once it commits.

## Failures

Dispatching happens after the flush has been committed, so a failing dispatch does not make `flush()` throw: the error is logged on the `meilisearch` channel, and the affected documents are out of date until you run `meilisearch:import`.

## Dispatching messages yourself

The handlers are registered even without Doctrine, so objects served by a [custom data provider](custom-data-providers) can be (re)indexed asynchronously by dispatching the message yourself:

```php
use Meilisearch\Bundle\Messenger\IndexSearchablesMessage;

// Index name => class name => normalized identifiers
$bus->dispatch(new IndexSearchablesMessage(['actor' => [Actor::class => [1, 2, 3]]]));
```