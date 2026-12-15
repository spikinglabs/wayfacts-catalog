# Wayfacts catalog

**Wayfacts is open data that makes life decisions in Europe easier.** Where to live, what
childcare costs, what to do with the children this weekend: the facts are public but
scattered. Wayfacts collects them into small, documented datasets and lists them here.

This repository is the catalog: one static website for all Wayfacts datasets, with search,
schemas, freshness of every collection job, and SQL on the data in the browser.

## Rules for a Wayfacts dataset

1. **It serves a named decision.** The decision is written first, then the data that helps.
2. **It is new as a table.** Data that an official portal already offers as a file or API is
   linked, not copied.
3. **It is safe to republish.** Open licences and official documents first; otherwise facts
   only. The terms read for each source are kept in the dataset's `evidence/` folder.
4. **It recurs.** Sources change on a schedule and are collected on one.
5. **No personal data.**

## Datasets

Each dataset lives in its own public repository, collected with
[gleanyard](https://github.com/kausalflow/gleanyard) on GitHub Actions.

| Dataset | Decision it helps with | Source and licence |
| --- | --- | --- |
| [pt-lisboa-events-family](https://github.com/spikinglabs/pt-lisboa-events-family) | What to do with children in Lisbon today or this week | Agenda Cultural de Lisboa, CC BY 4.0 |

## Naming convention

`{country}-{place}-{domain}-{subject}`, lowercase, joined with hyphens.

| Part | Rule | Examples |
| --- | --- | --- |
| country | ISO 3166-1 two-letter code | `pt`, `de` |
| place | Optional. City in its local spelling, ASCII only. Left out for country-wide data | `lisboa`, `koeln`, `muenchen` |
| domain | One word from the fixed list below | `events` |
| subject | What the dataset holds, one or two words | `family`, `kita-fees` |

Domains: `events`, `places`, `costs`, `housing`, `mobility`, `childcare`, `health`,
`environment`. A new domain is added here before a repo uses it.

Examples: `pt-lisboa-events-family`, `pt-lisboa-places-playgrounds`, `de-costs-kita-fees`.

The same parts are GitHub topics on each repo and tags in the catalog: `wayfacts`,
`country-pt`, `place-lisboa`, `domain-events`.

## Adding a dataset

1. Create a public repo named by the convention, from
   [gleanyard-template](https://github.com/kausalflow/gleanyard-template).
2. Write `research.md` (starting with the decision), `schema.yaml` and the sources. Keep the
   `dataherb` block in `gleanyard.yaml` with the tags above.
3. Add `catalog/<repo-name>.md` here and the job to `status.sources` in
   `dataherb.config.yml`. See [docs/adding-datasets.md](docs/adding-datasets.md).

## Build locally

```bash
uv sync
uv run dataherb catalog validate
uv run dataherb catalog build   # writes dist/
uv run dataherb catalog serve   # http://127.0.0.1:8000
```

The site rebuilds on every push to `main` and once a day.

## Secrets

This repository is public and holds no secrets. The build uses only GitHub's own short-lived
run token. The optional MCP server (`mcp/`) stays off until Cloudflare credentials are added
under **Settings → Secrets**; they never go into files.

## Credits

Built with [DataHerb Explorer](https://github.com/DataHerb/dataherb-explorer) (MIT, Lei Ma and
DataHerb contributors). Each dataset keeps the licence of its sources.
