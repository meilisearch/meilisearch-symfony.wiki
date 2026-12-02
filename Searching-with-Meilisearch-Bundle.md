Once you've configurated all of your indexes and indexed some documents you should be good to search them!

A basic search in your `Quote` entity can be:

```php
<?php

namespace App\Controller;

use App\Entity\Quote;
use Meilisearch\Bundle\SearchManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class QuoteController extends AbstractController
{
    #[Route('/search')]
    public function search(SearchManagerInterface $searchManager, Request $request): Response
    {
        $searchQuery = $request->query->get('q') ?? '';

        $results = $searchManager->search(Quote::class, $searchQuery);

        return $this->render(
            'quote/index.html.twig',
            [
                'quotes' => $results->getHits(),
                'q' => $searchQuery,
            ]
        );
    }
}
```

`SearchManagerInterface` takes no `ObjectManager`: it resolves the index from the class alone. The
older `SearchService`, whose `search()` took the manager as its first argument, is deprecated since
0.16, and the two are not interchangeable - passing a manager to this one is an argument-count
error.

## What `search()` returns

`search()` returns a `SearchResults` object, not an array. It is `Countable`, `IteratorAggregate`
and `ArrayAccess`, so `count($results)` and `foreach` work directly, which is why simple code that
treats it as an array appears to work. Everything the engine reported is on it:

```php
$results->getHits();                // the hydrated entities
$results->getEstimatedTotalHits();  // what the engine counted, before hydration
$results->getTotalPages();
$results->getFacetDistribution();
$results->getFacetStats();
$results->getRaw();                 // the untouched engine response
```

`getHits()` is the list of entities; the rest is what you need for pagination and facets.
 
⚠️ remember you **must** have indexed your data before doing searches (or at least create the indexes) to avoid index not found error!