## Create `meilisearch.yaml`

Configuration typically lives in the `config/packages/meilisearch.yaml` file.

This is how you define what entity or document you want to index and some other technical details like a prefix or the number of results.

> The documentation uses the [Symfony/demo](https://github.com/symfony/demo) app as an example; we are working with posts and comments.

### The Simplest Version

```yaml
meilisearch:
    url: '%env(MEILISEARCH_URL)%'          # URL of the Meilisearch server (mandatory)
    api_key: '%env(MEILISEARCH_API_KEY)%'  # API key to access the Meilisearch server
    indices:
        - name: posts
          class: App\Entity\Post

        - name: comments
          class: App\Entity\Comment
```

Then, define the `MEILISEARCH_URL` and `MEILISEARCH_API_KEY` as environment variables. A Meilisearch
running without a master key needs no `api_key` at all - it has no default and is not required.

> **Those indices are not called `posts` and `comments` in Meilisearch.** With no `prefix` set, the
> bundle uses the current environment followed by an underscore, so the index above is `dev_posts`
> in dev and `prod_posts` in prod. Nothing warns you: you will simply not find `posts` when you look
> in Meilisearch, or when you point another client at it.
>
> Set `prefix: ''` to opt out and use the names as written.

_More about [Meilisearch authentication and API keys](https://www.meilisearch.com/docs/learn/security/master_api_keys#master-key-and-api-keys)._

### A complete example

```yaml
meilisearch:
    url: '%env(MEILISEARCH_URL)%'
    api_key: '%env(MEILISEARCH_API_KEY)%'
    nbResults: 8                    # Default search limit (default: 20)
    batchSize: 250                  # Items per write to Meilisearch (default: 500)
    prefix: '%env(SEARCH_PREFIX)%'  # Use a prefix for index names based on env var
    doctrineSubscribedEvents: []    # disable doctrine events (turn off realtime sync)
    serializer: serializer          # Service normalizing your objects (default: serializer)
    http_client: psr18.http_client  # See Configuring Http Client
    indices:
        -   name: posts
            class: App\Entity\Post
            enable_serializer_groups: true

        -   name: comments
            class: App\Entity\Comment
```

> `nbResults` is the **default** search limit, not a cap. It is applied as Meilisearch's `limit`
> parameter, and a `limit` you pass to `search()`, `rawSearch()` or a `SearchQuery` wins over it.

### Every per-index option

| Option | Default | Meaning |
|---|---|---|
| `name` | - | required. The index name, before the `prefix` above is applied. |
| `class` | - | required. The class indexed here. It does not have to be a Doctrine entity. |
| `type` | `orm` | `orm` or `custom`. See [Custom Data Providers](custom-data-providers). |
| `data_provider` | `null` | Service id loading the objects. Mandatory when `type: custom`. |
| `id_normalizer` | the default normalizer | Service turning an identifier into one document key, and back. |
| `primary_key` | `objectID` | The document field holding that key. This is the field the warning below is about. |
| `enable_serializer_groups` | `false` | Normalize with the `searchable` serializer group. See [Configure Searchable Data](configure-searchable-data). |
| `serializer_groups` | `['searchable']` | The groups to use instead, when the above is on. |
| `index_if` | `null` | Property path deciding whether an object belongs in the index. See [Index Data into Meilisearch](index-data-into-meilisearch). |
| `settings` | `{}` | Index settings pushed by `meilisearch:update-settings`. See [Configure Settings](configure-settings). |

## Declare an index with the `#[Index]` attribute

An index can be declared on the class itself instead of in `meilisearch.yaml`:

```php
use Meilisearch\Bundle\Attribute\Index;

#[Index]
final class Post
{
}
```

The attribute takes six optional arguments, each matching the per-index option of the same name:

| Argument | Type | Effect |
|---|---|---|
| `name` | `string` | The index name. See below for what an unnamed declaration joins. |
| `primaryKey` | `string` | The primary key of the index. |
| `serializerGroups` | `list<string>` | The groups the documents are serialized with. |
| `settings` | `array` | The index settings, in the shape `meilisearch.indices.settings` accepts. |
| `indexIf` | `string` | A property accessor path deciding whether an entry is indexed. |
| `classScoping` | `bool` | Whether documents carry a class discriminator. |

Classes are discovered from the directories listed under `meilisearch.attribute_paths`.

### What an unnamed declaration joins

`#[Index]` without a `name` joins the configured entry that already matches the class, and falls back to the short class name, lowercased, only when no entry matches. So a class configured in `meilisearch.yaml` as `ledgers` stays in `ledgers`; a class with no entry at all lands in an index named after it.

### The attribute and the configuration file together

Where both declare the same class, the attribute's values win, the way a later configuration fragment overrides an earlier one. `settings` is replaced whole rather than merged per key, which is the rule the settings node already carries, so an attribute that sets `settings` supplies all of them.

### Several indices on one class

The attribute is repeatable, so one class can be declared into several indices:

```php
#[Index(name: 'books')]
#[Index(name: 'catalog', settings: ['filterableAttributes' => ['type']])]
final class Book
{
}
```

## Several Classes in One Index

An index does not have to hold one kind of document. There are three ways to put several PHP classes into one index: the two below, and an [Aggregator](aggregators).

### Different classes under the same index name

Repeat `name` with a different `class`. Both classes are indexed into `tags`:

```yaml
meilisearch:
    indices:
        -   name: tags
            class: App\Entity\Tag
            index_if: isPublic

        -   name: tags
            class: App\Entity\Link
            index_if: isSponsored
```

> The primary key has to be unique **across** the classes that share the index. Two documents with the same `id` are one document to Meilisearch, so whichever is written second replaces the first.

### A subclass shares its parent's index

A class that extends a configured class is indexed into that class's index, with nothing extra to declare:

```php
class ContentItem {}
class Article extends ContentItem {}
class Podcast extends ContentItem {}
```

```yaml
meilisearch:
    indices:
        -   name: content
            class: App\Entity\ContentItem
```

With only `ContentItem` configured, `Article` and `Podcast` are indexed into `content`, and both are accepted wherever a class is expected - `search()`, `count()`, `clear()`, `delete()` and `searchableAs()`.

Listing a subclass in its own right still gives it its own index, so a configuration that names every class explicitly behaves as it always did.

> **Those operations act on the whole index, not on the subclass.** With `Article` and `Podcast` sharing `content`:
>
> - `count(Article::class)` and `rawSearch()` count the podcasts as well;
> - `search()` drops the siblings in PHP after the engine has already counted them, so `estimatedTotalHits` includes them and a page can hold fewer results than `limit`;
> - `clear(Article::class)` empties the index, podcasts included;
> - `delete(Article::class)` drops the shared index.
>
> So `clear()` and `delete()` on a class that shares its index remove documents belonging to its siblings.

## Multi-environment Setup

Usually, you need different configurations per environment so that you don’t work with production data while developing.

### Prefix

The first thing to do is to set a prefix per environment. You can create an extra configuration file for your development environment or rely on environment variables.

### Configuration file

Create a config file inside the `dev/` directory and override your default configuration.

```yaml
# config/packages/meilisearch.yaml
meilisearch:
    # ...
    prefix: app_prod_
    # ...

when@dev:
    meilisearch:
        prefix: app_dev_
```

### Environment Variables

In your config file, set the prefix as an environment variable.

```yaml
meilisearch:
    # ...
    prefix: '%env(MEILISEARCH_PREFIX)%'
    # ...
```

Then, define the `MEILISEARCH_PREFIX` variable in your `.env` file or your Apache/Nginx configuration. Symfony makes it easy to concatenate environment variables in the `.env` file.

The following example uses the `APP_ENV` environment variable to create a search prefix:

```yaml
MEILISEARCH_PREFIX=app1_${APP_ENV}_
```