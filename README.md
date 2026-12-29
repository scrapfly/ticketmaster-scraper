<p align="center">
  <a href="https://scrapfly.io/scrapers/ticketmaster"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Ticketmaster Scraper for Python. Artists and event discovery." width="100%">
  </picture></a>
</p>

# Ticketmaster Scraper for Python

Use `scrape_artist` for a list of performers. For events, pass the discovery page URL and your date filters to `scrape_discovery`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-ticketmaster) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/ticketmaster-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [ticketmaster.py](ticketmaster.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_artist` | `urls` | None |
| `scrape_discovery` | `base_url` | Additional keyword filters |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_artist '{"urls": ["URLS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_artist`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "artist_name": {"type": "string"},
      "ratingValue": {"type": ["number", "null"]},
      "bestRating": {"type": ["integer", "null"]},
      "ratingCount": {"type": ["integer", "null"]},
      "genre": {"type": ["string", "null"]},
      "events_count": {"type": "integer"},
      "events": {"type": "array", "items": {"type": "object"}},
      "reviews": {"type": "array", "items": {"type": "object"}}
    }
  }
}
```

<details>
<summary><code>scrape_discovery</code> · events, events_count, total_count</summary>

```json
{
  "type": "object",
  "properties": {
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "event_name": {"type": "string"},
          "event_url": {"type": "string"},
          "date": {"type": "string"},
          "time": {"type": ["string", "null"]},
          "venue_name": {"type": "string"},
          "venue_location": {"type": "string"},
          "ticket_url": {"type": "string"}
        }
      }
    },
    "events_count": {"type": "integer"},
    "total_count": {"type": "integer"}
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/ticketmaster-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
