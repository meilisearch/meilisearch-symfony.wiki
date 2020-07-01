## Indexing data
You have to define the entities/documents that should be indexed to MeiliSearch. You can do this by adding the entities/documents to your configuration file, under the `meili_search.indices` key.

Each entry under the indices key must contain the following attributes:
* `name` is the canonical name of the index in MeiliSearch
* `class` is the full class reference of the entity to index

For example, to index all posts:
```yaml
meili_search:
  indices:
    - name: posts
      class: App\Entity\Post
```

### Using serializer groups
Before sending your data to MeiliSearch, each entity is converted to an array using the Symfony built-in serializer. This option lets you define what attribute you want to index using the annotation `@Groups({"searchable"})`.

Example:
```yaml
meili_search:
  indices:
    - name: posts
      class: App\Entity\Post
      enable_serializer_groups: true
```

## Batching
By default, calls to MailiSearch to index or remove data are batched per 500 items. You can easily modify the batch size in your configuration.
```yaml
meili_search:
  batchSize: 250
```
The import command also follows this parameter to retrieve data via Doctrine. If you run out of memory while importing your data, use a smaller `batchSize` value.
