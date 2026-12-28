# Coin Strike Online house ads

Project 12650 uses this feed for banners, interstitials, and rewarded placements in the Android app `strike.online.coin`.

[Live ad configuration](https://vachek-hooves.github.io/12650-CoinStrikeOnline-inhouse-ads/config.json)

GitHub Pages publishes the root of `main`. After GitHub Pages publishes an update, fully close and reopen the app while online to fetch the latest config.

## Campaign setup

The three `real_coin_fullscreen_*` creatives run between spins and in rewarded placements. The bottom banner is off. To turn it back on, set `placements` to `["banner"]` on `coin_strike_lightning_fruit_banner`.

To change the promoted app, update both `store_url` and `bundle_id` on each creative for the campaign. Android opens the Play Store listing for `bundle_id` first and uses `store_url` as the fallback.

Place campaign images in `media/` and list the campaigns in the `creatives` array in `config.json`.

| Field | Value |
| --- | --- |
| `id` | A stable, unique campaign identifier |
| `format` | `image`, `video`, or `text` |
| `placements` | An array containing `banner`, `interstitial`, or `rewarded` |
| `image_url` | An absolute HTTPS URL for an image or banner |
| `media_url` | An absolute HTTPS URL for a video |
| `title`, `body`, `cta_text` | Player-facing copy |
| `artwork_cta` | Optional for full-screen images with a button drawn into the artwork. Set `center_y` to the vertical center and `width` to the button width as fractions of the image. The tap area is centered horizontally. |
| `bundle_id` | The promoted Android app's application ID |
| `store_url` | The approved store destination, if supplied separately |
| `weight` | A positive integer used for selection |
| `active_from_epoch`, `active_to_epoch` | Optional UTC epoch seconds for the campaign window |

Banners use `image_url`. Timing fields ending in `_ms` use milliseconds. Set `engine_enabled` to `false` to pause the feed.

This repository and its hosted content are public. Keep credentials, signing files, and private creative assets outside it.
