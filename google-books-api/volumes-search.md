# Google Books API: Search (Volumes) Endpoint

## Overview

The **Volumes: list** endpoint (commonly called the "Search" endpoint)
lets you search Google's book catalog using a keyword similar to
searching on Google Books itself. You can search broadly with a plain
keyword, or narrow results using field filters like title or author.

## Key Parameters

| Parameter      | Description                                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `q`            | The search query. Supports plain keywords (`q=twilight`) or field filters combined inside the same parameter (see note below) |
| `key`          | Your API key                                                                                                                  |
| `maxResults`   | Number of results to return. Acceptable values are 0 to 40, default is 10                                                     |
| `langRestrict` | Restrict results to a specific language (e.g. `langRestrict=en`)                                                              |
| `intitle:`     | Field filter — restricts the search to the book's title (used inside `q`)                                                     |
| `inauthor:`    | Field filter — restricts the search to the author's name (used inside `q`)                                                    |

## Example Request (General Query)

```
https://www.googleapis.com/books/v1/volumes?q=twilight&key=YOUR_API_KEY
```

## Example Response — General Query (shortened, 3 of 920 items)

```json
{
  "kind": "books#volumes",
  "totalItems": 920,
  "items": [
    {
      "kind": "books#volume",
      "id": "ZfjzX7M8zt0C",
      "volumeInfo": {
        "title": "Twilight",
        "authors": ["Stephenie Meyer"],
        "publishedDate": "2007-07-18",
        "pageCount": 379,
        "categories": ["Young Adult Fiction"],
        "averageRating": 3.5,
        "ratingsCount": 654
      },
      "saleInfo": {
        "saleability": "FOR_SALE",
        "isEbook": true,
        "listPrice": { "amount": 8.99, "currencyCode": "USD" }
      }
    },
    {
      "kind": "books#volume",
      "id": "wM-NDwAAQBAJ",
      "volumeInfo": {
        "title": "Twilight Unbound: The Stephenie Meyer Story",
        "authors": ["Ryan Burton"],
        "publishedDate": "2015-01-01",
        "pageCount": 50,
        "categories": ["Comics & Graphic Novels"]
      },
      "saleInfo": {
        "saleability": "NOT_FOR_SALE",
        "isEbook": false
      }
    },
    {
      "kind": "books#volume",
      "id": "3fLACwAAQBAJ",
      "volumeInfo": {
        "title": "Interdisciplinary Approaches to Twilight",
        "authors": ["Mariah Larsson", "Ann Steiner"],
        "publishedDate": "2016-03-17",
        "pageCount": 269,
        "categories": ["Social Science"]
      },
      "saleInfo": {
        "saleability": "NOT_FOR_SALE",
        "isEbook": false
      }
    }
  ]
}
```

> Note: the full `description` and `searchInfo.textSnippet` fields are
> left out of this example on purpose, they're publisher-written book
> blurbs, which is third-party copyrighted text. In your real response
> they can be several paragraphs long per book.

## Example Request (Filtered Query)

```
https://www.googleapis.com/books/v1/volumes?q=intitle:twilight+inauthor:stephenie+meyer&key=YOUR_API_KEY
```

## Example Response — Filtered Query (shortened, 2 of 33 items)

```json
{
  "kind": "books#volumes",
  "totalItems": 33,
  "items": [
    {
      "kind": "books#volume",
      "id": "ZfjzX7M8zt0C",
      "volumeInfo": {
        "title": "Twilight",
        "authors": ["Stephenie Meyer"],
        "publishedDate": "2007-07-18",
        "pageCount": 379,
        "averageRating": 3.5,
        "ratingsCount": 654
      }
    },
    {
      "kind": "books#volume",
      "id": "_EHOtwEACAAJ",
      "volumeInfo": {
        "title": "Breaking Dawn",
        "subtitle": "Twilight",
        "authors": ["Stephenie Meyer"],
        "printType": "BOOK"
      }
    }
  ]
}
```

## Important Notes

- **General keyword vs. filtered query, same pattern as YouTube
  Search.** A plain query (`q=twilight`) returned `totalItems: 920`,
  with a mixed bag of results: the original novel, a biography graphic
  novel about the author ("Twilight Unbound"), and an academic analysis
  book ("Interdisciplinary Approaches to Twilight") all because they
  loosely match the word "twilight" somewhere in their metadata. Adding
  field filters narrows this down to `totalItems: 33`:

  ```
  q=intitle:twilight+inauthor:stephenie+meyer
  ```

  This is the exact same lesson from the YouTube Search doc: a broad
  keyword search prioritizes _relevance_, not precision so expect to
  filter or post-process results on your end.

- **`totalItems` is an estimate, not a fixed number.** Running the
  exact same query (`q=twilight`) at different times returned different
  counts (848 in one test, 920 in another). This mirrors `totalResults`
  behavior in the YouTube Data API, don't treat this number as an
  exact, stable count.

- **Field filters (`intitle:`, `inauthor:`) are not separate
  parameters, they live inside `q`.** This one trips people up at
  first: you don't pass `intitle=twilight` as its own URL parameter.
  Instead, you write it directly inside the `q` value itself, like
  `q=intitle:twilight`. You can combine multiple filters in one query
  by chaining them with `+`, e.g.
  `q=intitle:twilight+inauthor:stephenie+meyer`.

- **The API key is technically "optional" but don't count on it.**
  Google's own docs list `key` as optional for public data requests.
  In practice, unauthenticated requests share a much smaller quota
  pool, and can hit `quotaExceeded` or `PERMISSION_DENIED` errors
  without a key attached. Lesson learned: always attach a `key`
  parameter, even for simple searches.

- **Not every volume has every field.** In the filtered response
  above, `Breaking Dawn` (`_EHOtwEACAAJ`) is missing fields like
  `publishedDate`, `description`, `averageRating`, and `imageLinks`
  all present on other items in the same response. Always check a
  field exists before relying on it in your code; don't assume every
  volume looks like the first one you tested with.

## When to Use This Endpoint

- The user types a book title, author name, or general keyword and you
  need to show a list of possible matches (a search bar / discovery
  feature).
- You want to narrow a search to a specific title or author using
  `intitle:` / `inauthor:` filters, rather than relying purely on
  relevance ranking.
- You don't yet have a specific volume ID once you do (from an
  `items[].id` in this response), you can look up full details on that
  one book using its ID.
