## Create `meili_search.yaml`
Configuration typically lives in the `config/packages/meili_search.yaml` file for a Symfony 4 application.

This is how you define what entity or document you want to index and some other technical details like a prefix or the number of results.

> The documentation uses the [Symfony/demo](https://github.com/symfony/demo) app as an example; we are working with posts and comments.

### The simplest version
```yaml
meili_search:
  indices:
    - name: posts
      class: App\Entity\Post

    - name: comments
      class: App\Entity\Comment
```

### A more complete example
```yaml
meili_search:
  nbResults: 8                  # Retrieve less results on search (default: 20)
  prefix: %env(SEARCH_PREFIX)%  # Use a prefix for index names based en env var
  doctrineSubscribedEvents: []  # disable doctrine events (turn off realtime sync)
  indices:
    - name: posts
      class: App\Entity\Post
      enable_serializer_groups: true

    - name: comments
      class: App\Entity\Comment
```
