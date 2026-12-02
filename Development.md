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
