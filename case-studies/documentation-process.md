# Case Study: Documenting Search Endpoints Across Two APIs

## Background

As part of building a technical writing portfolio, I documented the
Search/Volumes endpoints of two different APIs: the YouTube Data API
and the Google Books API. I chose these because they're both
search-based endpoints, which let me compare how similar concepts
(keyword search, relevance ranking, field filters) are implemented
differently across two real-world APIs and where their
documentation falls short for a newcomer.

## Process

1. **Hands-on testing first, writing second.** For every parameter I
   documented, I made the actual API call myself (via ReqBin/Postman)
   rather than paraphrasing the official docs. This mattered more than
   expected, several details I wrote about only became clear after
   seeing a real response, not from reading a definition.
2. **Comparing related endpoints.** For YouTube, I documented both
   `search.list` and `videos.list` side by side, which made their
   differences (keyword vs. ID lookup, basic vs. detailed data) much
   clearer than documenting either one in isolation.
3. **Revisiting and correcting my own drafts.** More than once, I
   caught inconsistencies in my own documentation by re-checking it
   against the raw API response, described in detail below.

## Challenges & What I Learned

**Inconsistent example data.** While writing the YouTube Search doc, I
initially wrote "only 2 of 5 items are shown" in an example response,
but one of the notes referenced a video ID that wasn't actually in
those 2 items. Re-checking my original raw response, I found the ID
_was_ real, it was just further down in the results I hadn't
included. I fixed this by showing 3 items instead of 2, so every claim
in the notes could be directly verified against the example above it.
This taught me to always double check that every ID or number I
reference in my notes section actually appears in my example response
— otherwise a reader has no way to verify my claim.

**A parameter mix-up led to a wrong example.** For the Google Books
API, I wrote an example meant to show a general, unfiltered search
(`q=twilight`), but one of my saved responses was actually from a
filtered query (`intitle:twilight inauthor:stephenie meyer`). I only
caught this by checking the `previewLink` field embedded in the raw
response, which showed the exact query string used. Both results
looked plausible on their own (a few dozen books about Twilight), so
without that check I would have published a factually wrong comparison.
This reinforced a habit I now use for every API doc: trace every
example back to the exact request that produced it before publishing,
rather than trusting that I remembered which response went with which
query.

**Approximate counts aren't unique to one API.** I noticed that
Google's `totalItems` field (in Books) and `totalResults` (in YouTube)
both returned different numbers for the exact same query across
separate requests. Neither official doc calls this out explicitly in
a way that's easy to find. Documenting this as an explicit "don't rely
on this number being exact" note felt like a small addition, but it's
the kind of practical detail that saves a developer from building
logic around a number that isn't stable.

## Key Takeaways

- **Verify, don't assume.** Even when a claim "sounds right," I
  learned to trace it back to an actual raw response before
  publishing it twice, my first draft was wrong in ways I wouldn't
  have caught without this habit.
- **Patterns transfer across APIs.** The "broad keyword = messy
  results" behavior I found in YouTube Search turned out to apply
  almost identically to Google Books, documenting two APIs back to
  back made this transferable pattern much easier to spot and explain
  clearly.
- **Good documentation shows evidence, not just claims.** Wherever
  possible, I made sure every "note" in my docs pointed to something
  visible in the example response above it, rather than asking the
  reader to just take my word for it.
