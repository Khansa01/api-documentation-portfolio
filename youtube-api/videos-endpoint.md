# YouTube API: Search vs Videos:list

## Overview

When working with the YouTube Data API, there are two very different ways
to get information about a video: the **Search** endpoint and the
**Videos:list** endpoint. They might look similar at first glance, but
they serve very different purposes.

## Quick Comparison

|                   | Search Endpoint                                       | Videos:list Endpoint           |
| ----------------- | ----------------------------------------------------- | ------------------------------ |
| **Input**         | A keyword (`q=...`)                                   | A specific video ID (`id=...`) |
| **Result**        | Possibly many videos, relevance is a "best guess"     | Exactly one video no ambiguity |
| **Data returned** | Basic info only (title, short description, thumbnail) | Much more detailed data        |

In simple terms: **Search** is like typing something into a search
bar and getting a list of possible matches. **Videos:list** is like
already knowing the exact video you want and asking the API, "tell me
everything about this one."

## New Fields You Only Get From Videos:list

These fields don't appear in a Search response at all they're
exclusive to Videos:list:

- **`tags`** A list of keywords the uploader set on the video (mainly
  for SEO/search purposes). This array can be long and often includes
  terms in multiple languages.
- **`categoryId`** A numeric code representing the video's category
  (e.g., `"10"` means Music).
- **`statistics`** the biggest difference:
  - `viewCount` total views
  - `likeCount` total likes
  - `commentCount` total comments
  - `favoriteCount` almost always `"0"` (see note below)
- **`localized`** A version of the title/description adapted to
  whatever language you requested (if `relevanceLanguage` or `hl` was
  set).
- **Full description text** Videos:list returns the _entire_ original
  description (social links, credits, etc.), while Search only gives a
  short preview snippet.

## Note on Full Descriptions

Since Videos:list returns the complete description, it can include long
text including full song lyrics if the uploader included them. When
writing example responses in your docs, it's best to shorten the
description to just the first sentence or two, rather than pasting the
whole thing. Full lyrics are copyrighted, so reproducing them verbatim
in a public repo could cause issues.

## Worth Noting: `favoriteCount`

> **Note:** `favoriteCount` is a legacy field that YouTube no longer
> actively uses. It will almost always return `"0"`, regardless of the
> video This is a holdover from an old feature. YouTube stopped using it, but never removed it from the API

## Example Request

```
https://www.googleapis.com/youtube/v3/videos?part=snippet,statistics&id=0EKbEP2L32M&key=YOUR_API_KEY
```

## Example Response (shortened)

```json
{
  "kind": "youtube#videoListResponse",
  "etag": "PyksPpYuD6S-MLDGV6qtXENXNB4",
  "items": [
    {
      "kind": "youtube#video",
      "etag": "CryRSY8hLdMYwZTj3hioDKwKkHA",
      "id": "0EKbEP2L32M",
      "snippet": {
        "publishedAt": "2024-04-20T00:00:00Z",
        "channelId": "UCqECaJ8Gagnn7YCbPEzWH6g",
        "title": "Taylor Swift - Fresh Out The Slammer (Official Lyric Video)",
        "description": "Watch the official lyric video for \"Fresh Out The Slammer\" by Taylor Swift, from 'THE TORTURED POETS DEPARTMENT'... [truncated for brevity]",
        "thumbnails": {
          "default": {
            "url": "https://i.ytimg.com/vi/0EKbEP2L32M/default.jpg",
            "width": 120,
            "height": 90
          },
          "medium": {
            "url": "https://i.ytimg.com/vi/0EKbEP2L32M/mqdefault.jpg",
            "width": 320,
            "height": 180
          },
          "high": {
            "url": "https://i.ytimg.com/vi/0EKbEP2L32M/hqdefault.jpg",
            "width": 480,
            "height": 360
          },
          "standard": {
            "url": "https://i.ytimg.com/vi/0EKbEP2L32M/sddefault.jpg",
            "width": 640,
            "height": 480
          },
          "maxres": {
            "url": "https://i.ytimg.com/vi/0EKbEP2L32M/maxresdefault.jpg",
            "width": 1280,
            "height": 720
          }
        },
        "channelTitle": "Taylor Swift",
        "categoryId": "10",
        "liveBroadcastContent": "none",
        "defaultLanguage": "en",
        "localized": {
          "title": "Taylor Swift - Fresh Out The Slammer (Official Lyric Video)",
          "description": "Watch the official lyric video for \"Fresh Out The Slammer\" by Taylor Swift, from 'THE TORTURED POETS DEPARTMENT'... [truncated for brevity]"
        }
      },
      "statistics": {
        "viewCount": "15151775",
        "likeCount": "99951",
        "favoriteCount": "0",
        "commentCount": "2665"
      }
    }
  ],
  "pageInfo": {
    "totalResults": 1,
    "resultsPerPage": 1
  }
}
```

## Summary

- Use **Search** when you don't know the exact video and need to
  discover candidates from a keyword.
- Use **Videos:list** when you already have a video ID and want
  complete, reliable details especially statistics.
- `favoriteCount` always showing `0` isn't a bug it's just deprecated.
- Truncate long description fields (especially ones with lyrics) in
  your public documentation to avoid copyright issues.
