This bundle allow you to configure settings for each indices the simple way as possible.

## Configure settings
Indices settings configuration is located in the same file `meili_search.yaml` when you configure your search indices:
```yaml
meili_search:
  indices:
    - name: posts
      class: App\Entity\Post
      settings:
        stopWords: ['the', 'a', 'an']
        attributesForFaceting: ['genres', 'publishedAt']
```
> For all available settings, check [this page](https://docs.meilisearch.com/guides/advanced_guides/settings.html) who describes all the settings available in MeiliSearch and how to configure them.

## Update settings
This bundle offers the `--update-settings` option of the command `meili:import` to update the indices settings:
```sh
php bin/console meili:import --update-settings
```


