## Require the dependency (with Composer)

First, install Meilisearch Bundle Integration via the `composer` package manager:

```bash
$ composer require meilisearch/search-bundle symfony/http-client nyholm/psr7
```

You could use any [PSR-18](https://www.php-fig.org/psr/psr-18/), compatible client with this SDK. No additional configurations are required.   
A list of compatible HTTP clients and client adapters can be found at [php-http.org](http://docs.php-http.org/en/latest/clients.html).

## Register, the bundle

The bundle is registered automatically. If it does not register, add the following entry to `config/bundles.php`.

```php
return [
    Symfony\Bundle\FrameworkBundle\FrameworkBundle::class => ['all' => true],
    // ... Other bundles ...
    Meilisearch\Bundle\MeilisearchBundle::class => ['all' => true],
];
```

## Meilisearch Configuration

You will also need to tell the bundle where Meilisearch is, and which API key to use. Both are
configuration keys: `url`, which defaults to `http://localhost:7700`, and `api_key`, which has no
default and is not required - a Meilisearch running without a master key needs none.

The examples throughout this documentation read them from the `MEILISEARCH_URL` and
`MEILISEARCH_API_KEY` environment variables, which you set in your `.env` file. Nothing in the
bundle requires those names; they are whatever your `meilisearch.yaml` refers to.

```dotenv
MEILISEARCH_URL=http://127.0.0.1:7700
MEILISEARCH_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

If you don't use environment variables, you can set them in your `parameters.yml` or `services.yml`.

```yaml
parameters:
    env(MEILISEARCH_URL): http://127.0.0.1:7700
    env(MEILISEARCH_API_KEY): xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> More information about [authentication](https://docs.meilisearch.com/reference/features/authentication.html).