# Sample: 78 US companies checked for Google Ads

`google-ads-check-us-companies-2026-12-18.csv` holds one row per domain: 78 domains of well known US companies in six
groups (ecommerce, B2B SaaS, dental and clinic chains, home services, insurance and finance, real estate), checked on
2026-12-18 with the [Google Ads Transparency Scraper - Advertisers & Ads Checker](https://apify.com/orbots/google-ads-transparency-scraper),
an unofficial Apify Actor built by orbots, in its advertiser check mode, with this input:

    { "queries": ["allbirds.com", "skims.com", "and the other domains of the list"], "regions": ["US"], "outputMode": "advertisers", "profile": false, "primaryAdvertiser": "mostAds" }

**This is a snapshot of one day and it changes over time.** Companies start and stop advertising, so run the check
again for an answer that holds today.

| Column | Meaning |
|---|---|
| `domain` | The domain checked. |
| `type` | The group we put the company in. |
| `has_ads` | `yes` when, on the day of the check, the Ads Transparency Center listed at least one ad shown in the US that points to the domain, at any date (no date filter was used, so a yes can be an old ad); `no` when it listed none. A yes does not prove that the company ran the ad itself. |
| `ad_count_min`, `ad_count_max` | The range of ads Google itself reported for the domain in the US: an estimate, not a count. |
| `advertiser_name` | The advertiser with the most ads on the latest ads read, as Google publishes it, only where it is the company itself or its parent company; empty otherwise and for a `no`. |
| `checked_on` | The day of the check (UTC). |

3 domains of the list were left out because every advertiser seen on their latest ads was another company; they are not in the file.

Unofficial tool. Orbots is not affiliated with, sponsored by, or endorsed by Google. "Google", "Google Ads" and "Ads
Transparency Center" are trademarks of Google LLC, used here only to describe the public data the Actor reads.
