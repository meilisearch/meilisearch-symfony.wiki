The `SearchManagerInterface` is your entry point for any operation with the Meilisearch engine:
- Index data
- Search
- Clear data

## Retrieving the `SearchManagerInterface`

Symfony ships with a lighter container, where only core services are registered. If your controller will be responsible for search-related tasks, you can inject the `SearchManagerInterface` into the constructor by type-hinting the `SearchManagerInterface` interface. Symfony will take care of instantiating the right implementation for you.

```php
<?php

namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Meilisearch\Bundle\SearchManagerInterface;

final class ExampleController extends AbstractController
{
    public function __construct(
        private readonly SearchManagerInterface $searchManager,
    ) {
    }
}
```

You can also inject it directly into the function you'll need:

```php
#[Route('/search')]
public function search(SearchManagerInterface $searchManager): Response 
{
    $hits = $searchManager->search(MyEntity::class, 'searched term'));
}

```