As Meilisearch client accepts any [psr18 http client](https://www.php-fig.org/psr/psr-18/), the default configured one is `psr18.http_client` which is provided by the Symfony.

If you need to customize http client, you have two options:

1. [Decorate](https://symfony.com/doc/current/http_client.html#extensibility) the `psr18.http_client` - this way your modifications will be applied automatically.  
Keep in mind that these modifications will also be applied when your app will do http calls in other places than meilisearch.

2. Or you can register [scoped http client](https://symfony.com/doc/current/http_client.html#scoping-client), [decorate it](https://symfony.com/doc/current/http_client.html#extensibility) and then configure bundle to use it:
```yaml
# config/packages/meilisearch.yaml
meilisearch:
    http_client: acme.http_client # service id of your http client
```

