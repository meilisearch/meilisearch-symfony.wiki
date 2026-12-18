## Prerequisite

Once you configured what entities/documents you want to index in Meilisearch, you are ready to send data.
In the following section, we consider the following configuration.

```yaml
meilisearch:
    indices:
        -   name: posts
            class: App\Entity\Post
        -   name: comments
            class: App\Entity\Comment
```

## Indexing manually

### Via CLI

Once your `indices` config is ready, you can use the built-in console command to batch import all existing data.

```sh
# Import all indices
php bin/console meilisearch:import

# Choose what indices to re-index by passing the index name
php bin/console meilisearch:import --indices=posts,comments

# Choose a batch size to index your data. In this example, your documents will be added 1000 by 1000.
php bin/console meilisearch:import --batch-size 1000

# Import setting a timeout
php bin/console meilisearch:import --response-timeout=<timeout in ms>
```

Reindex without downtime - documents go to temporary indices which are then swapped in, so searches
keep hitting the old data until the new set is complete:

```sh
php bin/console meilisearch:import --swap-indices
```

Resume a long import that stopped part way, skipping the first N batches:

```sh
php bin/console meilisearch:import --skip-batches=12
```

Before re-indexing everything, you may want to clear the index first, see [how to remove data](#removing-manually).

Also, if you want to only create indexes without importing your data to Meilisearch:

```sh
# Create all indexes (based on the existing models)
php bin/console meilisearch:create

# Create the post and comments indexes
php bin/console meilisearch:create --indices=posts,comments
```

Each index is created with the `primary_key` its configuration declares (`objectID` unless you set one),
so the engine is told the key rather than inferring one from the first document it receives. That matters
on an empty index: an inferred key is the engine's guess at your documents' shape, and changing it later
means deleting the index.

### Programmatically

To index any entities/documents in your code, inject `SearchManagerInterface`. It takes the objects alone - a single entity or document, an array of them, or an array of different ones. No `ObjectManager` is passed: the index is resolved from each object's class.

```php
$searchManager->index($post);

$searchManager->index($posts);

$searchManager->index($postsAndComments);
```

## Removing Manually

### Via CLI

You may want to completely clear your indices (before re-indexing for example), you can use the `meilisearch:clear` or `meilisearch:delete` command.

```sh
# Clear all indices
php bin/console meilisearch:clear

# Choose what indices to clear by passing the index name
php bin/console meilisearch:clear --indices=posts,comments

# Remove the index
php bin/console meilisearch:delete --indices=posts,comments
```

### Programmatically

The same way you [index data](#indexing-manually), you can use the `remove` method to delete entries from the Meilisearch index.

```php
$searchManager->remove($post);

$searchManager->remove($posts);

$searchManager->remove($postsAndComments);
```

## Indexing Automatically via Doctrine Events

By default, the bundle listens to the following Doctrine events: `postPersist`, `postUpdate`, `preRemove`. Every time data are inserted, updated or deleted via Doctrine, your Meilisearch index will stay in sync.

You can easily modify which events the bundle subscribes to via the `doctrineSubscribedEvents` config key.

You can unsubscribe from all events by passing an empty array. This can become very handy if you are working with a queue (like RabbitMQ) or if you don't want to call Meilisearch in your dev environment.

```yaml
# Only insert new data (no update, no deletion)
meilisearch:
    doctrineSubscribedEvents: ['postPersist']

# Unsubscribe from all events
meilisearch:
    doctrineSubscribedEvents: []
```

## Indexing Conditionally

Most of the time, there are some of your items that you don't want to index. For instance, you may want to only index a post if it's published.

In your configuration, you can specify when a post should be indexed via the `index_if` key. Because we rely on the [PropertyAccess component](https://symfony.com/doc/current/components/property_access.html) you can pass a method name, a class property name, or even a nested key in a property array.

The property must evaluate to `true` to index the entity and false to bypass indexing. If you’re updating an entity via doctrine and this property evaluates to false, the entity will be removed.

### Example with a Method or a Property

```yaml
meilisearch:
    indices:
        -   name: posts
            class: App\Entity\Post
            index_if: isPublished
```

In this case, `isPublished` could be a method or a class property.

With a method:

```php
class Post
{
    public function isPublished()
    {
        return !is_null($this->published_at);
    }
}
```

With a property:

```php
class Post
{
    public $isPublished = true;
}
```

### Example with an Array

```yaml
meilisearch:
    indices:
        -   name: posts
            class: App\Entity\Post
            index_if: config.indexable
```

In this case, the bundle will read this value.

```php
class Post
{
    public $config = ['indexable' => false];
}
```
## Inspecting and Compacting

```sh
php bin/console meilisearch:stats
```

Reports what the engine holds per index - document count, whether it is currently indexing, and the
field distribution - which is the quickest way to tell a configuration problem from an empty index.

```sh
php bin/console meilisearch:compact
```

Asks Meilisearch to compact its database.
