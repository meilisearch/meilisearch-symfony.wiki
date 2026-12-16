### The web profiler panel

When the Symfony profiler is enabled - normally `dev`, wherever the `profiler` service exists - the bundle
registers a **Meilisearch** panel and a toolbar block, and nothing has to be configured to get it.

It records every call that goes through `SearchManagerInterface`, not just searches: the method, the
indexes it touched, the query and parameters, how long it took in milliseconds, the memory it used, and
what came back.

Two consequences worth knowing:

- The panel exists **only** where the profiler does. The compiler pass returns early when there is no
  `profiler` service, so the manager is left undecorated and an application that never opens the toolbar
  pays nothing for it - there is no production overhead to switch off.
- It works by decorating `meilisearch.manager`. If you decorate that service yourself, the panel sees the
  calls that reach it through your decorator, so the order of decoration decides what is recorded.

Use it to find the N+1 shape this bundle makes easy to write by accident: one search per row in a loop
shows up as a column of near-identical calls, each cheap on its own.

### How to use a git version from meilisearch-php?

Sometimes you want to develop a feature or a fix across both libraries, meilisearch-php and meilisearch-symfony. This is how to point this bundle's checkout at a local meilisearch-php:

```diff
# composer.json of meilisearch-symfony

  "require": {
    "php": "^8.1",
    "ext-json": "*",
-   "meilisearch/meilisearch-php": "^1.16 || 2.0.0-beta.8",
+   "meilisearch/meilisearch-php": "dev-main as 1.2.3",
    "symfony/config": "^6.4 || ^7.0 || ^8.0",
    "symfony/property-access": "^6.4 || ^7.0 || ^8.0",
    "symfony/serializer": "^6.4 || ^7.0 || ^8.0"
  },
+ "repositories": [
+   {
+     "type": "vcs",
+     "url": "/home/meili-php"
+   }
+ ],


# docker-compose.yml

  environment:
    - MEILISEARCH_URL=http://meilisearch:7700
  depends_on:
    - meilisearch
  links:
    - meilisearch
  volumes:
    - ./:/home/package:rw,cached
+   - ../meilisearch-php/:/home/meili-php
```

Restart your container, remove the `composer.lock` and run `composer install`.

### How to use a `local` directory version from meilisearch-symfony?

This one is the other way round: it goes in the composer.json of the **application** using the bundle, and points it at your checkout of meilisearch-symfony. The package is `meilisearch/search-bundle`.

```diff
# composer.json of your application

  "require": {
-   "meilisearch/search-bundle": "^0.16",
+   "meilisearch/search-bundle": "@dev",
  },
+ "repositories": [
+   {
+     "type": "path",
+     "url": "/home/meili-symfony"
+   }
+ ],


# docker-compose.yml

  environment:
    - MEILISEARCH_URL=http://meilisearch:7700
  depends_on:
    - meilisearch
  links:
    - meilisearch
  volumes:
    - ./:/home/package:rw,cached
+   - ../meilisearch-symfony/:/home/meili-symfony
```

Restart your container, remove the `composer.lock` and run `composer install`.
