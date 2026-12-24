# OSINT Sources & Disinformation Watchlist

[![Validate datasets](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/actions/workflows/validate.yml/badge.svg)](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/actions/workflows/validate.yml)
[![Monthly link check](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/actions/workflows/link-check.yml/badge.svg)](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/actions/workflows/link-check.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Release](https://img.shields.io/github/v/release/Leapfrog-LSA/osint-sources-disinfo-watchlist)](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/releases)
[![Stars](https://img.shields.io/github/stars/Leapfrog-LSA/osint-sources-disinfo-watchlist)](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/stargazers)
[![Issues](https://img.shields.io/github/issues/Leapfrog-LSA/osint-sources-disinfo-watchlist)](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/issues)

Two companion CSV datasets for open-source intelligence (OSINT) and due-diligence work:

- **`Fonti_OSINT.csv`** — a curated catalogue of reliable, ongoing sources (media, open data, corporate registries, sanctions/PEP lists, cybersecurity intel, etc.)
- **`disinfo_sources_master.csv`** — a watchlist of documented disinformation domains, impersonation clones, and fake-news networks

They are kept in the same repo because they're produced and maintained together as part of the same research workflow, but they serve opposite purposes: one is a "trust these" list, the other is a "watch out for these" list.

## Contents

```
Fonti_OSINT.csv              the source catalogue
disinfo_sources_master.csv   the disinformation watchlist
scripts/validate.py          checks both files; run before opening a PR
scripts/stats.py             counts both files; checks this README says the same
scripts/check_links.py       checks every URL still resolves; runs monthly in CI
scripts/name_check.py        checks a page states the name a row would give it
scripts/discover_candidates.py   draws candidates from a curated directory
scripts/sample_batch.py      draws the review sample for a bulk import
CHANGELOG.md                 what changed, by release
CONTRIBUTING.md              conventions and data-quality rules
CITATION.cff                 citation metadata
```

Both files are UTF-8, comma-separated, with a header row and no index column. Every field is optional except `Macro-categoria`, `Sottosezione`, `Fonte` and `URL` — and, in the watchlist, `domain`, `campaign`, `source`, `evidence_level` and `cats_flag`.

```python
import pandas as pd

sources = pd.read_csv("Fonti_OSINT.csv")
italian_feeds = sources[
    sources["Paese / Area"].eq("IT") & sources["RSS Feed"].notna()
]
```

A multi-value field splits on `/`, and every token stands on its own:

```python
sources["Lingua"].str.split("/")          # "EN/FR" -> ["EN", "FR"]
sources["Paese / Area"].str.split("/")    # "GB/IE" -> ["GB", "IE"]
```

## `Fonti_OSINT.csv`

7,466 sources across 12 macro-categories:

| Category | Sources |
|---|---:|
| Media & Testate Giornalistiche | 2,274 |
| Settori Specifici (AI/dev tools, finance, sector-specific) | 2,233 |
| Open Data & Trasparenza | 1,055 |
| Registri Aziendali & Corporate Intelligence | 481 |
| Statistiche & Dati Macroeconomici | 452 |
| Cybersecurity & Digital OSINT | 241 |
| Sanzioni, PEP & Compliance | 189 |
| Geopolitica & Intelligence | 158 |
| Fact-Checking & Disinformazione | 121 |
| Social Media & Media Monitoring | 107 |
| Diritti Umani & Giudiziario | 109 |
| Sostenibilità & ESG | 46 |

### Columns

| Column | Contents |
|---|---|
| `Macro-categoria` | One of the 12 categories above |
| `Sottosezione` | Finer grouping within the category |
| `Fonte` | Name of the source |
| `URL` | Homepage or section entry point |
| `RSS Feed` | Feed URL, where one exists |
| `Lingua` | Publishing language(s) — see below |
| `Paese / Area` | Country or geographic scope — see below |
| `Accesso` | What it costs to use — see below |
| `Note` | Short factual context |
| `Provenienza` | Which directory the row came from, and in which batch — see below |

**`Paese / Area`** is not always a country, because not every source has one. A token is any of:

| Form | Example | Meaning |
|---|---|---|
| ISO 3166-1 alpha-2 | `IT`, `US`, `BR` | A single country |
| ISO 3166-2 style subdivision | `IT-Lombardia`, `GB-SCT`, `ES-CT` | A region within a country |
| Region label | `Globale`, `Pan-Africa`, `MENA`, `LatAm`, `Balcani` | Supranational scope, where no single country applies |

Several tokens can be joined with `/` (e.g. `GB/IE`, `IT-Puglia/IT-Basilicata`). **Every token is independently valid**, so splitting on `/` always yields parseable values — there are no bare fragments that depend on a neighbouring token for meaning.

**`Lingua`** uses uppercase ISO 639 codes (`IT`, `EN`, `AR`), joined with `/` when a source publishes in more than one (`EN/FR`, `AR/EN`). `Multi` marks broadly multilingual sources. Three-letter codes appear where no two-letter code exists (e.g. `TET` for Tetum).

**`Accesso`** is a controlled vocabulary: `Gratuito`, `Pubblico`, `Freemium`, `A pagamento`, `Open Source`, `Commerciale`, `Community`, `Premium`, `Enterprise`, `Self-hosted`, `Waitlist`.

**`Provenienza`** records which directory a row came from and in which batch, as `<list>:<YYYY-MM>` — `ifcn:2026-08`, `opensanctions:2026-08`, `ifcn:2026-09`, `unsd:2026-09`, `wikipedia.nso:2026-09`, `wikipedia.cb:2026-09`, `occrp:2026-09`, `first:2026-09`, `bis:2026-09`, `mom:2026-09`, `doaj:2026-09`, `ricerca.it:2026-09`, `wipo:2026-11`, `egmont:2026-11`, `gleif:2026-11`, `ganhri:2026-11`, `efcsn:2026-11`, `dataportals:2026-11`, `ror:2026-11`, `wikidata:2026-11`. `scripts/discover_candidates.py` stamps it automatically; rows added by hand leave it empty.

It exists so that a batch can be *measured* and, if it turns out to be bad, *removed in one operation*. A single directory that produces a high rate of dead links six months later is a fact you can only establish if you know which rows came from it — and a bad batch of two thousand rows cannot be undone by re-reading them one by one.

Month granularity is deliberate: the batch is the unit a review sample accepts or rejects, and the unit the monthly link check can score. A finer timestamp would split one batch into many and make both meaningless.

Empty means "not determined", as everywhere else here. The 5,063 unstamped rows are the ones that predate the column, plus the handful added one at a time since; the former were curated by hand over time and their origin is genuinely unknown, and labelling them with a guess would defeat the point of having the field.

### Field coverage

Optional fields are filled only where the value could be established from the source itself — an empty cell means "not determined", never "none".

| Field | Filled |
|---|---:|
| `Note` | 100% |
| `Paese / Area` | 92% |
| `Lingua` | 87% |
| `RSS Feed` | 30% |
| `Accesso` | 5% |

`Accesso` is sparse largely by nature: most entries are public bodies, databases and portals with no single access tier.

`RSS Feed` was filled in December 2026: every source without a feed was tried at the address its home page advertises and at the usual paths, and a feed was entered only where it carried recent entries and belonged to the source of its row. An empty cell therefore means that no feed was found that way, or that one was found and not confirmed — some of those may exist. Many entries are registers, authorities and tools that publish none.

## `disinfo_sources_master.csv`

226 documented disinformation domains and platform accounts, three main clusters:

- **Doppelganger campaign** (51 entries) — Russian state-linked infrastructure (SDA/Structura/ANO Dialog) cloning major outlets: Bild, Der Spiegel, Süddeutsche Zeitung, Der Tagesspiegel, T-Online, Welt, FAZ, Neues Deutschland, The Guardian, Mail Online, Reuters, Fox News, ANSA, and others. Sourced from Qurium (2022) and DFRLab (2024).
- **PAPERWALL** (123 entries) — websites posing as local news outlets in 30 countries while operated from China, which [Citizen Lab (2024)](https://citizenlab.ca/2024/02/paperwall-chinese-websites-posing-as-local-news-outlets-with-pro-beijing-content/) attributes to the PR firm Haimai. For 120 of them the public registry shows the domain was registered before the report and has not been registered again since; each row's `notes` gives the date.
- **Italian fake-news / satire network** (50 entries) — typo-squats, hoax sites, and declared satire, sourced from [Bufalopedia's list](https://bufalopedia.blogspot.com/p/siti-creatori-di-bufale.html) (last updated 2020-05-05) and [BUTAC's Black List](https://www.butac.it/the-black-list/).

### Columns

| Column | Contents |
|---|---|
| `domain` | The disinformation domain itself |
| `impersonated_outlet` | Name of the outlet being imitated |
| `authentic_domain` | The real outlet's domain, or `N/A` if it imitates no one specific |
| `country` | Country targeted or hosting, same conventions as `Paese / Area` above |
| `tld` | Top-level domain |
| `first_seen` | `YYYY-MM-DD` or `YYYY`, where known |
| `campaign` | Campaign or network the entry belongs to |
| `attribution` | Who is assessed to be behind it, and by whom |
| `source` | Who documented it, with the document's date and address — a document checked to name the domain |
| `evidence_level` | How it was established — see below |
| `cats_flag` | Classification — see below |
| `notes` | Context needed to read the row correctly |

**`evidence_level`** — `forensic` (technical/infrastructure analysis), `journalistic` (newsroom reporting), `judicial` (court or law-enforcement action), `debunker` (fact-checking organisation). Combined with `+` when more than one applies (`forensic+judicial`).

**`cats_flag`** — `disinformation_clone`, `fake_news_portal`, `fake_news_site`, `satire_recognizable`, `suspect_source`, `suspected`.

Note that `satire_recognizable` marks **declared satire** (The Onion, Lercio) — included so it can be recognised and excluded, not because it is deceptive.

## Validation

Both files are checked on every push and pull request by [`scripts/validate.py`](scripts/validate.py) — header and field count, required fields, URL format, duplicate URLs, repeated source names, language and country codes, the controlled vocabularies above, and — in the watchlist — that every `domain` is an address on the web: a domain, or an account or section on a platform, never the name of a person or organisation.

Run it locally before opening a PR:

```bash
python scripts/validate.py
```

It needs no dependencies beyond the Python standard library, and reports every problem it finds with a line number rather than stopping at the first.

Two of its rules are worth knowing because they are deliberately narrow:

**Duplicate URLs are compared by what they identify, not how they are spelled.** Scheme, `www.`, a default port and a trailing slash come off first, so `http://x.org/news` and `https://www.x.org/news/` are one row, not two. The query string stays — `?id=1` and `?id=2` are different pages.

**A repeated host is a warning, not an error**, and only when one row's URL sits *inside* another's. 123 hosts appear on more than one row and almost all of them should: `bbc.com/news` and `bbc.com/news/world` are different desks. Flagging every repeated host would report a hundred pairs of nothing, so the check looks for nesting instead — which found 11 pairs when it was written, about a third of them one source entered twice under two names, and finds 13 on the catalogue today. That precision is too low to fail a build on, so these print, are counted, and leave the exit code alone.

**A country code that disagrees with its own note is a warning too.** Every wrong country found so far has been a *valid* ISO code, so the format check accepts it and always will: `SD` for three South Sudanese outlets, `BZ` — Belize — for a South Tyrol paper, `BE` — Belgium — for a Belarusian one where a language tag had been copied into the wrong column, and `MX` for the Albuquerque Journal, from "New Mexico". Nothing in those rows is malformed; the only thing that disagrees is the prose beside them. So the check reads the place a `Note` opens with and compares it to the code. It is a warning because this catalogue deliberately files some sources by subject rather than by publisher — 38 North is a US think tank writing about North Korea — and those are indistinguishable from a mistake without reading the row.

**The figures in this README are checked too.** The total, the twelve category counts, the coverage percentages, the number of unstamped rows, the list of batches and the size of the watchlist are compared with the CSVs by [`scripts/stats.py`](scripts/stats.py) on every push and pull request, so a change that adds rows has to update this page in the same change:

```bash
python scripts/stats.py            # print the current figures
python scripts/stats.py --check    # fail if this README disagrees
```

Before that check existed the figures were recomputed by hand at each release, and `v0.5.1` shipped a `CITATION.cff` that was ten rows behind the catalogue.

The same workflow runs the scripts' own test suite:

```bash
python -m unittest discover -s scripts -p "test_*.py"
```

The 191 tests cover [`scripts/check_links.py`](scripts/check_links.py) (61), which decides what gets proposed for removal from the catalogue and where the findings are posted; [`scripts/validate.py`](scripts/validate.py) (54); [`scripts/name_check.py`](scripts/name_check.py) (41), the rule a page has to pass before it becomes a row; [`scripts/stats.py`](scripts/stats.py) (20); and [`scripts/sample_batch.py`](scripts/sample_batch.py) (15), which draws the review sample for a bulk import. Each of the three faults that removed a live source in `v0.5.0` has a test named after the source it killed, so a failure says which row is about to be lost. They make no network requests.

### Link checking

`scripts/validate.py` checks that a URL is *well-formed* — it never fetches it. Whether a source is still live is checked separately, on a schedule, by [`scripts/check_links.py`](scripts/check_links.py) via [`.github/workflows/link-check.yml`](.github/workflows/link-check.yml), because dead links accumulate silently between pushes otherwise.

Every URL in both files is fetched once a month. Three things make this different from a plain HTTP status check:

- **A URL that answers isn't necessarily the URL on file.** Every other rule here asks whether a request succeeded; this one asks where. A redirect to a different site, a different section, or a bare home page means the stored address is stale — and because it answers `200`, no status check will ever say so. The Tanzania chamber's domain lapsed and redirected to an online-gambling site while being reported healthy every month. For a `RSS Feed` cell the test is stricter: the body has to be a feed *with entries*, since a valid empty feed passes every other check. None of these are removal candidates — a page that moved is a stale cell, not a dead source.
- **A single failed request doesn't mean a link is dead.** Large sites routinely block automated clients. A URL that fails is retried up to three times, spaced out with a delay and a different browser identity each time, and a response that looks like an anti-bot challenge (Cloudflare, Akamai, PerimeterX and similar) is reported separately from one that never resolves at all — the two need different follow-up.
- **HTTP 200 is not proof of life.** The response body is checked for parked-domain and for-sale pages, the same failure mode that got past a plain status check in `v0.2.0` (see [`CHANGELOG.md`](CHANGELOG.md)).
- **Only the site may condemn the site.** A finding counts as a candidate for removal only when the server answers `404`/`410`, or the domain serves a placeholder. A refused or reset connection, a DNS failure, a timeout, a bot wall and a `200` with an empty body each get their own category and are reported as saying nothing about whether the source exists. Each run also opens with a control probe against reference sites: if those can't be reached, the run can't tell a dead source from its own broken networking, and it offers no removal candidates at all.

  This rule was added in `v0.5.1`, after `v0.5.0` removed 21 sources on the older logic. At least three were alive — among them **VERA Files**, an IFCN verified signatory — condemned by a connection reset, an empty body, and a stock web-server placeholder string. Retrying caught none of it, because the retries repeated the same request from the same network.

Findings are posted as comments on a single recurring issue, found by its title — *Monthly link check — recurring findings* ([#3](https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/issues/3)) — rather than a fresh issue every run, so a URL that keeps failing month after month is visible in one place. What someone has to act on comes first and in full: removal candidates, then addresses that answer somewhere other than where the catalogue says. Inconclusive results follow, at most 20 per category, with the complete list in the workflow run's summary and log. A report longer than GitHub allows in one comment is split into numbered comments rather than cut. The report's header says how many findings are actually removal candidates, and whether the run was healthy enough to be believed at all. The workflow never edits either CSV — a flagged row still needs a human to confirm it, from a different network, before removing or fixing it, per [`CONTRIBUTING.md`](CONTRIBUTING.md).

Run it locally the same way:

```bash
python scripts/check_links.py
```

Run anywhere but GitHub Actions, it prints the findings and stops there — it never posts, even with a `GITHUB_TOKEN` in the environment.

### Finding new sources

[`scripts/discover_candidates.py`](scripts/discover_candidates.py) grows the catalogue without lowering the bar for what goes into it. Candidates come from an already-curated directory rather than open scraping, each is fetched for real, and `Lingua` and `Paese / Area` are filled only from a signal on the candidate's own page — an `<html lang>` attribute, a non-generic ccTLD — and left empty otherwise.

```bash
python scripts/discover_candidates.py --source ifcn
python scripts/discover_candidates.py --source opensanctions
```

Two directories are wired up: the IFCN's verified signatories, and OpenSanctions' catalogue of the official publishers it aggregates. The batches drawn from other directories — listed under [Where the data comes from](#where-the-data-comes-from) — were read with one-off scripts that are not in this repository; what they share with this one is the rule in [`scripts/name_check.py`](scripts/name_check.py), described below. It never touches `Fonti_OSINT.csv` — it writes a separate review file with the same columns, for a human to check and merge by hand. The OpenSanctions source in particular needs that review: its publisher list is noisy enough that a keyword filter can't carry the whole job.

**A candidate that is alive is not yet a candidate that is who the directory says.** A directory's addresses go stale while still answering `200` with a full page. Of the addresses GLEIF's list of registration authorities gave in November 2026, three had changed hands — the ones listed for the Marshall Islands' Ministry of Finance and for the Bank of Sierra Leone now serve gambling pages — and GANHRI's member list links Spain's ombudsman to the Slovak human rights centre. So before a candidate becomes a row, its own page has to state its own name, and [`scripts/name_check.py`](scripts/name_check.py) is that rule:

```bash
python scripts/name_check.py "Registro Mercantil Central" https://www.rmc.es
```

A page passes if it prints the acronym the name carries, *every* distinctive word of the name, or has the name as its domain. Passing is necessary, not sufficient — a server's default page and a ministry's portal standing in for an office it hosts both pass a rule like this — so whatever passes is still read by a person. Failing means "not confirmed", never "wrong".

One caveat worth knowing: its verification calls the same `check_url()` the link checker uses, so **a candidate it rejects has not had a second opinion**. `v0.5.0` treated a rejection here as independent corroboration of one there and dropped a live IFCN signatory on the strength of the same mistake counted twice.

## Versions

Changes are tracked in [`CHANGELOG.md`](CHANGELOG.md). Released versions are tagged, so a specific snapshot can be pinned:

```bash
git clone --branch v1.5.0 https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist.git
```

A major version bump would signal a change to the column structure or to the meaning of an existing column. Adding, correcting or reclassifying rows does not.

Filenames carry no version number — the git tag is what identifies a snapshot, so the paths above stay stable across releases.

> **Moved in v0.3.0:** the catalogue was renamed from `Fonti_OSINT_v.0.1.csv` to `Fonti_OSINT.csv`. Links to the old path resolve only up to the `v0.2.0` tag.

## Where the data comes from

Rows imported in bulk carry a `Provenienza` stamp naming the directory they came from (see above). A directory is where a candidate was found, not the authority for the row. From September 2026 every batch was fetched and checked against the names it carries before it was added. The two August batches, `ifcn:2026-08` and `opensanctions:2026-08`, were not: they shipped with a `Note` ending in "verifica consigliata" ("verification recommended"). They were checked in November 2026, together with 102 older rows carrying the same note, and the note was removed from the 149 that passed. **Where a `Note` still ends in "verifica consigliata", the row is not confirmed** — 88 rows, which could not be read from the checking network or did not state who they are.

| Stamp | Directory | Its terms | What was taken from it |
|---|---|---|---|
| `ifcn:*` | [IFCN signatories](https://ifcncodeofprinciples.poynter.org/), Poynter | public list | name and website of each fact-checker |
| `opensanctions:2026-08` | [OpenSanctions](https://www.opensanctions.org/) index of its data sources | data under [CC BY-NC 4.0](https://www.opensanctions.org/licensing/) — **non-commercial** | name and website of the public authority publishing each list — see below |
| `unsd:2026-09` | UN Statistics Division directory of national statistical offices | public directory | name and website of each office |
| `wikipedia.nso:2026-09`, `wikipedia.cb:2026-09` | Wikipedia lists and articles | text under CC BY-SA 4.0 | the official website a list or article links to |
| `bis:2026-09` | BIS list of member central banks | public list | name and website of each bank |
| `occrp:2026-09` | OCCRP member centres | public list | name and website of each outlet |
| `first:2026-09` | FIRST member teams | public directory | name and website of public-sector and research-network CERTs only |
| `mom:2026-09` | Media Ownership Monitor, RSF / Global Media Registry | public site | name and address of each country project |
| `doaj:2026-09` | DOAJ | metadata under CC0 | one row: the directory itself |
| `wipo:2026-11` | [WIPO Directory of IP Offices](https://www.wipo.int/en/web/country-profiles/directory-ip-offices) | online content under [CC BY 4.0](https://www.wipo.int/en/web/terms-of-use) | name and website of each IP office; each row credits WIPO in `Note` |
| `egmont:2026-11` | [Egmont Group](https://egmontgroup.org/members-by-region/) member list | public list | name and website of each Financial Intelligence Unit |
| `gleif:2026-11` | [GLEIF Registration Authorities List](https://www.gleif.org/en/about-lei/code-lists/gleif-registration-authorities-list), v1.9 of 2026-09-30 | a code list published by GLEIF, whose [LEI data terms](https://www.gleif.org/en/meta/lei-data-terms-of-use) are CC0 | name, jurisdiction, website and RA code of each business register or registration authority; each row gives its RA codes in `Note` |
| `ganhri:2026-11` | [GANHRI](https://ganhri.org/membership/) member list | public list | name, website and accreditation status (A or B) of each national human rights institution |
| `efcsn:2026-11` | [EFCSN](https://members.efcsn.com/signatories) verified members | public list | name and website of each fact-checker whose verification was current when read |
| `dataportals:2026-11` | [dataportals.org](https://dataportals.org/), a community directory of open data portals | no licence stated in its repository | the address of each portal; the name is the one the portal gives itself |
| `ror:2026-11` | [ROR](https://ror.org/), the Research Organization Registry, organisations of type *government* | data under [CC0](https://ror.org/about/) | name, country, website and ROR id of national, regional and international public authorities; each row gives its ROR id in `Note` |
| `wikidata:2026-11` | [Wikidata](https://www.wikidata.org/), items with an official website in classes of official body (stock exchanges, legislatures, electoral commissions, supreme courts, standards bodies, national libraries and archives, and others) | data under CC0 | name, country, website and Wikidata id; each row gives its id in `Note` |
| `ricerca.it:2026-09` | a file prepared for this repository | — | Italian sources, each verified individually |

From every directory, only facts were taken — the name of a body, the address of its website and, where a row says so, an identifier or status the directory assigns — and each address was checked as described above. No directory's descriptions, rankings or other content were copied: the `Note` text is this repository's own.

**OpenSanctions.** The 52 rows stamped `opensanctions:2026-08` list public authorities that publish sanctions and PEP lists, identified through OpenSanctions' index of the sources it collects. OpenSanctions licenses its data for non-commercial use only. What these rows hold is the name and official website of a public authority — 21 of them confirmed at the authority's own site in November 2026, the rest still marked "verifica consigliata". If you plan to reuse these particular rows commercially, check [OpenSanctions' terms](https://www.opensanctions.org/licensing/) first. Filtering them out is one line: `sources[~sources["Provenienza"].str.startswith("opensanctions", na=False)]`.

**The watchlist.** Every row of `disinfo_sources_master.csv` cites, in `source`, the document that named the domain, with its date and its address. Each of those documents was fetched in November 2026 and checked to name the row's domain: Qurium's 2022 Doppelganger report, DFRLab's 2024 article, Correctiv's 2024 investigation, Bufalopedia's list of hoax sites (last updated 2020-05-05) and BUTAC's Black List. The 123 PAPERWALL rows cite Citizen Lab's 2024 report, whose appendix names each domain; the report was fetched and its appendix read in November 2026, and each domain's registration date was read from the public registry the same day.

## Legal notice and corrections

**The watchlist reports what others documented, as of when they documented it.** A classification in `disinfo_sources_master.csv` — `fake_news_site`, `disinformation_clone` and the rest — is an attribution to the document in `source`, at that document's date. It is not a finding by the maintainers about whoever holds the domain today. Domains lapse and are registered again by people with no connection to their past; where a domain is known to have changed state since its source, `notes` says so and says when it was checked.

**It lists places on the web, never people.** The `domain` column holds a domain, or an account or section on a platform, and `scripts/validate.py` rejects anything else. Rows that carried the name of a person or an organisation instead of an address were removed in November 2026.

**The catalogue points to sources; it does not license them.** This repository's licence covers the two CSV files and the scripts. The sources they point to have their own terms, which apply to anything you take from them.

**Corrections and removals.** Anyone — including the current holder of a listed domain — can ask for an entry to be corrected or removed by opening an issue with the **Report a data problem** template. Say which entry, what is wrong, and how you know. Requests are handled under the rules in [CONTRIBUTING.md](CONTRIBUTING.md#removing-entries): a domain shown to have changed hands since its source is updated or removed, not defended. If the request is not something you want to discuss in public, open a minimal issue saying so, and the maintainers will arrange a private channel.

## License and citation

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) — see [`LICENSE`](LICENSE). You may use, adapt, and redistribute the datasets, including commercially, as long as you credit Leapfrog-LSA / LAWARA AI — with the caveat on the OpenSanctions rows in [Where the data comes from](#where-the-data-comes-from).

For a ready-made citation, use the **Cite this repository** button on the repository page, or see [`CITATION.cff`](CITATION.cff).
