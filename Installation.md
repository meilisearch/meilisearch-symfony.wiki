## Require the dependency (with Composer)

First, install MeiliSearch Bundle Integration via the `composer` package manager:

```bash
$ composer require meilisearch/search-bundle symfony/http-client nyholm/psr7
```

You could use any [PSR-18](https://www.php-fig.org/psr/psr-18/) compatible client to use with this SDK. No additional configurations are required.   
A list of compatible HTTP clients and client adapters can be found at [php-http.org](http://docs.php-http.org/en/latest/clients.html).

## Register the bundle

The bundle is registered automatically. If it does not register, add the following entry to `config/bundles.php`.

```php
return [
    Symfony\Bundle\FrameworkBundle\FrameworkBundle::class => ['all' => true],
    // ... Other bundles ...
    MeiliSearch\Bundle\MeiliSearchBundle::class => ['all' => true],
];
```

## MeiliSearch Configuration

You will also need to provide the MeiliSearch URL and Master key.

By default, they are loaded from environment variables `MEILISEARCH_URL` and `MEILISEARCH_MASTER_KEY`.

If you use `.env` config file, you can set them there.

```dotenv
MEILISEARCH_URL=http://127.0.0.1:7700
MEILISEARCH_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

If you don't use environment variables, you can set them in your `parameters.yml`.

```yaml
parameters:
    env(MEILISEARCH_URL): http://127.0.0.1:7700
    env(MEILISEARCH_API_KEY): xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> For more information about authentication, see documentation here: https://docs.meilisearch.com/guides/advanced_guides/authentication.html