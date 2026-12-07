# YouTube API: Search Endpoint

## Overview

The **Search** endpoint (`search.list`) lets you find videos, channels,
or playlists using a keyword similar to typing something into
YouTube's search bar. Unlike `videos.list`, you don't need to know any
ID in advance; you just provide a query and the API returns the best
matching results, ranked by relevance (by default).

This makes Search the right starting point when you only know _roughly_
what you're looking for, rather than a specific video.

## Key Parameters

| Parameter           | Description                                                      |
| ------------------- | ---------------------------------------------------------------- |
| `q`                 | The search keyword (e.g. `q=taylor swift fresh out the slammer`) |
| `part`              | Which parts of the resource to return (usually `snippet`)        |
| `type`              | Restrict results to `video`, `channel`, or `playlist`            |
| `maxResults`        | Number of results to return (default 5, max 50)                  |
| `order`             | Sort order: `relevance` (default), `date`, `viewCount`, `rating` |
| `regionCode`        | Bias results toward a specific country                           |
| `relevanceLanguage` | Bias results toward a specific language                          |

## Example Request

```
https://www.googleapis.com/youtube/v3/search?part=snippet&q=taylor+swift+fresh+out+the+slammer&type=video&maxResults=5&key=YOUR_API_KEY
```

## Example Response (shortened)

```json
{
  "kind": "youtube#searchListResponse",
  "nextPageToken": "CAUQAA",
  "regionCode": "US",
  "pageInfo": {
    "totalResults": 422702,
    "resultsPerPage": 5
  },
  "items": [
    {
      "kind": "youtube#searchResult",
      "id": {
        "kind": "youtube#video",
        "videoId": "0EKbEP2L32M"
      },
      "snippet": {
        "publishedAt": "2024-04-20T00:00:00Z",
        "channelId": "UCqECaJ8Gagnn7YCbPEzWH6g",
        "title": "Taylor Swift - Fresh Out The Slammer (Official Lyric Video)",
        "description": "Watch the official lyric video for \"Fresh Out The Slammer\" by Taylor Swift, from 'THE TORTURED POETS DEPARTMENT'...",
        "channelTitle": "Taylor Swift",
        "liveBroadcastContent": "none",
        "publishTime": "2024-04-20T00:00:00Z"
      }
    },
    {
      "kind": "youtube#searchResult",
      "id": {
        "kind": "youtube#video",
        "videoId": "U6STZ75lBq0"
      },
      "snippet": {
        "publishedAt": "2024-04-25T23:25:06Z",
        "title": "taylor swift - fresh out the slammer (traducida al español + lyrics)",
        "channelTitle": "my mess",
        "liveBroadcastContent": "none"
      }
    },
    {
      "kind": "youtube#searchResult",
      "id": {
        "kind": "youtube#video",
        "videoId": "TjWcyzNojvs"
      },
      "snippet": {
        "publishedAt": "2024-08-23T14:48:02Z",
        "title": "Taylor Swift - Fresh Out The Slammer #taylorswift",
        "description": "",
        "channelTitle": "Renato Costa",
        "liveBroadcastContent": "none",
        "publishTime": "2024-08-23T14:48:02Z"
      }
    }
  ]
}
```

> Only 3 of 5 returned items are shown here for brevity, the full
> response contains 5 items (`resultsPerPage: 5`).

## Important Notes

- **The video ID is nested differently here.** Unlike `videos.list`
  (where the ID is `items[].id`), in Search the video ID is found at
  `items[].id.videoId`. This trips up a lot of people the first time.
- **`totalResults` is an estimate, not exact.** For this query it
  returned `422,702` YouTube doesn't actually count every matching
  video, it gives an approximate number. Broad keywords will almost
  always show a large, imprecise figure like this.
- **Results can be messy/duplicated content, in multiple languages and
  formats.** For the same song, this search returned the official
  video, a Spanish-translated fan lyric version (`U6STZ75lBq0`), and a
  short-form clip with no description (`TjWcyzNojvs`) all ranked
  together by relevance, not separated by "official" status or content
  type. If your app only wants official content, you'll likely need
  extra filtering (e.g. by `channelId`).
- **An empty `description` is possible.** As seen in `TjWcyzNojvs`
  above, not every uploader fills in this field, don't assume it will
  always contain text.
- **No `statistics` field.** Search only returns basic `snippet` data
  (title, description, thumbnail, channel). If you need view count,
  like count, tags, or category, take the `videoId` from this response
  and make a follow-up call to `videos.list`.
- **Pagination uses `pageToken`, not page numbers.** This response
  includes `nextPageToken: "CAUQAA"` pass that value as the
  `pageToken` parameter in your next request to get the following page
  of results.
- **Quota cost is high.** A single Search call costs significantly more
  API quota than a `videos.list` call, so avoid calling Search
  repeatedly when you already know the video ID.

## When to Use This Endpoint

- The user types a keyword and you need to show a list of matching
  videos (like a search bar feature).
- You don't yet know the specific video, channel, or playlist ID.
- You're building a "discovery" feature rather than looking up details
  of something already identified.

For anything where you already have the ID, use **`videos.list`**
instead it's cheaper on quota and returns far more detail.
