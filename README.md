# Coin Strike Online house ads

Project 12650 uses this feed for banners, interstitials, and rewarded placements in the Android app `strike.online.coin`.

[Live ad configuration](https://vachek-hooves.github.io/12650-CoinStrikeOnline-inhouse-ads/config.json)

GitHub Pages publishes the root of `main`. Updates to the feed and eligible campaigns are picked up when the app next refreshes its ad config.

## Campaign setup

Add approved assets to `media/` and add the campaign to the `creatives` array in `config.json`. The feed starts with an empty array.

| Field | Value |
| --- | --- |
| `id` | A stable, unique campaign identifier |
| `format` | `image`, `video`, or `text` |
| `placements` | An array containing `banner`, `interstitial`, or `rewarded` |
| `image_url` | An absolute HTTPS URL for an image or banner |
| `media_url` | An absolute HTTPS URL for a video |
| `title`, `body`, `cta_text` | Player-facing copy |
| `bundle_id` | The promoted Android app's application ID |
| `store_url` | The approved store destination, if supplied separately |
| `weight` | A positive integer used for selection |
| `active_from_epoch`, `active_to_epoch` | Optional UTC epoch seconds for the campaign window |

Banners use `image_url`. Timing fields ending in `_ms` use milliseconds. Set `engine_enabled` to `false` to pause the feed.

This repository and its hosted content are public. Keep credentials, signing files, and private creative assets outside it.
