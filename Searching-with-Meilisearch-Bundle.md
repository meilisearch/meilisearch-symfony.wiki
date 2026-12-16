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
 
## Several queries in one request

`multiSearch()` sends every query in a single request and returns one `SearchResults` per query, in the order asked for. A query names the class it searches, not an index:

```php
use Meilisearch\Bundle\Contracts\SearchQuery;

[$quotes, $authors] = $searchManager->multiSearch([
    new SearchQuery(Quote::class, $term),
    new SearchQuery(Author::class, $term, ['limit' => 5]),
]);
```

`SearchQuery` takes the class, the query string (default `''`) and search parameters (default `[]`). An empty list of queries returns an empty list without calling Meilisearch.

## The rest of the search manager

Everything below is on `Meilisearch\Bundle\SearchManagerInterface`. The bundle also ships an older
`Meilisearch\Bundle\SearchService` contract, and it does **not** declare these methods - if you type-hint
that one, `removeBy()`, `facetSearch()` and `count()` are not there and the delete methods have different
return types. Type-hint `SearchManagerInterface`.

```php
$searchManager->isSearchable(Quote::class);   // is this class (or its parent) configured?
$searchManager->searchableAs(Quote::class);   // the index name WITH the prefix, e.g. "dev_quotes"
$searchManager->count(Quote::class, $term);   // hits, without hydrating anything
$searchManager->rawSearch(Quote::class, $term); // the engine response, unhydrated
$searchManager->getConfiguration();           // the resolved bundle configuration
```

`isSearchable()` answers for a class or an object, and is the check to make before calling anything that would otherwise throw `NotSearchableException`.

Deleting works at two levels, and they take different arguments:

```php
$searchManager->clear(Quote::class);                 // empty the index, keep it
$searchManager->delete(Quote::class);                // drop the index the class maps to
$searchManager->deleteByIndexName('dev_quotes');     // drop an index by its own name
$searchManager->removeBy(Quote::class, 'year < 2000');  // delete the documents a filter matches
```

`deleteByIndexName()` is the only one that takes an index name rather than a class, and it applies **no prefix** - pass the name as Meilisearch knows it. `searchableAs()` is how you get that name for a configured class.


⚠️ remember you **must** have indexed your data before doing searches (or at least create the indexes) to avoid index not found error!

`removeBy()` deletes documents without touching the index itself, and the filter is Meilisearch's own
filter expression - `string|array`, the same shape the engine takes, so an array is a list of expressions.
Every one of these returns a `Meilisearch\Contracts\Task`: the work is queued engine-side, so read the
task if you need to know it finished.

## Searching the values of a facet

`facetSearch()` searches the *values* of one facet rather than the documents, which is what populates a
"filter by genre" box as the user types in it:

```php
use Meilisearch\Contracts\FacetSearchQuery;

$result = $searchManager->facetSearch(Quote::class, (new FacetSearchQuery())
    ->setFacetName('author')
    ->setFacetQuery('pra')
);
```

The query is built by the PHP client, not by this bundle: `FacetSearchQuery` comes from
`Meilisearch\Contracts` and is fluent, and the result is a `Meilisearch\Search\FacetSearchResult`.
`setFacetName()` is the one setter you always need - the rest (`setFacetQuery()`, `setQuery()`,
`setFilter()`, `setMatchingStrategy()`, `setAttributesToSearchOn()`) narrow it further.

The facet has to be filterable in the index settings, or Meilisearch rejects the request.
