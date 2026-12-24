# Changelog

All notable changes to these datasets are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions are dated; dataset releases don't carry a compatibility promise the
way software does, but a major version bump signals a change to the column
structure or to the meaning of an existing column.

## [Unreleased]

### Changed

- `README.md` brought up to date after the feed work. The field-coverage
  section no longer calls `RSS Feed` sparse "by nature": it says how the
  column was filled and what an empty cell now means. The repeated-host
  figures are re-measured after `v1.5.0` (123 hosts, 13 nested pairs), in
  the README and in `scripts/validate.py`. The section on finding sources
  says that the batches from other directories were read with one-off
  scripts that are not in the repository.

- `RSS Feed` corrected on 28 rows. On 2026-12-24 the address on file
  answered with an error, a web page or an empty feed, or, for The Quint,
  carried the entertainment section only. Each new address is on the
  source's own domain (Prachatai English now lives at `prachataienglish.com`,
  where its old address redirects) and returned current entries in repeated
  fetches from one network. RNZ Pacific now has the Pacific feed, not the
  general one.

### Removed

- `RSS Feed` emptied on 43 rows whose address answers `404` or `410`
  (2,297 → 2,254 rows with a feed). The answer was the same on 2026-12-24
  from two networks, an ordinary connection and a cloud one, and on the last
  check with two different clients. No working feed covering the whole source
  was found in its place. The rows themselves stay.

### Added

- `RSS Feed` filled on 1,189 existing rows (1,108 → 2,297, 15% → 31%). No
  row was added or removed and no other field changed.

  Every source without a feed was tried on 2026-12-24 at the address its home
  page advertises and at the usual paths. 1,504 had a feed with at least
  three entries and a recent one. Each was fetched a second time, and 315
  were left out: a feed shared by several rows or on another domain, a row
  that points at a section of a site, entries that link elsewhere or nowhere,
  comment feeds, feeds of one topic only, an empty title, or no answer the
  second time. Those cells stay empty; some of them may be right.

  A sample of 60, drawn with a fixed seed, was fetched once more and read:
  all 60 belong to the source of their row. Two did not answer at first; one
  did on a retry, and the feed of Tajikistan's Agency on Statistics did not,
  after being read twice the same day. All fetches came from one network.

## [1.5.0] — 2026-12-23

### Added

- Six sources added by hand, each fetched and read on 2026-12-23:
  **OpenAlex**, **OpenReview**, **AlgorithmWatch**, **OECD.AI** and the
  **AI Incident Database** under `AI, LLM & Ricerca Scientifica`, and
  **IDEAS/RePEc** under `Ricerca Economica & Policy`. 7,461 → 7,466 rows
  with the removal below.

  RePEc is entered at `ideas.repec.org`, its literature service, because
  `repec.org` answers on plain HTTP only and could not be read from here.
  AlgorithmWatch has no country: its home page does not state one, and the
  imprint address tried was `404`. The feeds of AlgorithmWatch, the AI
  Incident Database and OpenAlex (its blog's) were fetched and carry
  entries; OECD.AI has none at the address tried, so the cell is empty.

- 724 public authorities (`ror:2026-11`) and 202 open data portals
  (`dataportals:2026-11`). 6,296 → 7,222 rows.

  **Public authorities.** ROR, the Research Organization Registry, lists
  9,556 active organisations of type *government*, each with a website, a
  country and an identifier, under CC0. 5,368 had a host the catalogue did
  not, once municipalities, universities, hospitals and laboratories were
  set aside by name. The inclusion rule was fixed before any page was read:
  a national authority, an authority of a federated state or region, or an
  international organisation, in an area the catalogue already has a
  subsection for. Read from the names alone, that kept 2,526 and left out
  2,843 — local government, research institutes, sub-offices, programmes.

  Of the 2,526, 1,445 could be fetched and had text to read; 949 could not
  be reached and 132 rendered too little. The first 900 of the 1,445 —
  national bodies whose page states their name — were read, each page
  fetched again by its reader: 728 accepted, 102 refused, 70 not reachable
  that time. Refused: bodies already in the catalogue under another domain,
  bodies dissolved or renamed whose old site still answers, domains that
  have changed hands, maintenance notices, laboratories that had passed the
  name triage. The other 545 have not been read and are not in.

  Each row is named as its site names itself — the current name where a
  ministry has been renamed since ROR recorded it — and carries its ROR id
  in `Note`.

  **Open data portals.** dataportals.org lists 702; 583 had a new host, 297
  could be read, and 205 were accepted: a portal had to offer datasets
  today, not a page about data, a pointer to another site, or a shell.

  **Second reading.** All 933 accepted rows were then read again,
  independently and with the instruction to find what the first reading
  had got wrong. 901 stood. 22 were right about the source and wrong in a
  field, and were corrected: ten names the site states differently, five
  languages — an English section entered with the languages of the whole
  site — and notes, a subsection, two addresses. Seven were removed: a
  forestry service whose pages carry injected gambling links, a statistics
  office already in the catalogue, an inspectorate dissolved in 2025 whose
  site says so, a ministry site frozen since 2021, and three city portals
  whose newest dataset is years old. Three could not be fetched the second
  time and stand on one reading.

  The first reading of 600 of the 900 authorities was done by a smaller
  model than the rest, after a comparison on 50 candidates: it gave the
  same verdict on 44 and was the stricter of the two on the other six,
  never the more permissive. The second reading was not delegated down.

- 177 official bodies from Wikidata (`wikidata:2026-11`) and 62 more public
  authorities from ROR. 7,222 → 7,461 rows.

  Wikidata gave 5,009 candidates with a new host, in classes that map onto
  a subsection: stock exchanges, legislatures, electoral commissions,
  supreme and constitutional courts, standards bodies, national libraries
  and archives, revenue services, development banks and some forty smaller
  ones. Classes too wide to mean anything were left out whole — diplomatic
  missions, "international organization", state-owned enterprises — and so
  were news agencies, because belonging to that class says nothing about
  reliability. 1,525 could be read and stated their name. The first 300,
  taken in rotation across the classes, were read: 177 accepted, 103
  refused, 20 not reachable. Wikidata files a city council beside a national
  parliament and a single tax office beside a revenue service; 87 of the
  refusals were for scope.

  The fourth lot of ROR candidates was almost entirely authorities of
  federated states and regions: 261 accepted of 300, 152 of them in the
  United States. All met the inclusion rule, and taking all of them would
  have tilted the catalogue. 63 were kept — justice, public health,
  treasuries and audit, revenue, electoral bodies, registers, financial
  supervision, statistics — and 198 set aside, not refused: departments of
  wildlife, parks, labour, agriculture and transport of individual states.

  All 240 were read a second time. 210 stood, 28 had a field corrected —
  thirteen names, among them bare names such as "Anti-Corruption
  Commission" that needed their country — one was removed as a sub-page of
  a legislature's site, and one could not be re-fetched.

- The 123 PAPERWALL rows were checked against their source by a reader who
  had not built them: the set is the report's appendix table exactly, the
  countries agree, and every outlet name is the title the site shows. One
  wording changed. `attribution` opened with "Cina —", which can be read as
  attributing the campaign to a state; the report attributes it to a PR
  firm based in China, and the row now says that.

- 123 watchlist domains of the PAPERWALL campaign: websites that pose as
  local news outlets in 30 countries while operated from China, named one by
  one in the appendix of Citizen Lab's report of 2024-02-07, which attributes
  the campaign to the PR firm Haimai. 103 → 226 rows.

  The report was fetched and its appendix table parsed — not the report's
  other domain tables, one of which lists every domain that ever shared an
  IP address with the network and includes strangers. Each domain was then
  looked up in the public registry and fetched. For 120 the registry gives a
  registration date before the report and no registration since, so the
  label names the registration the source documented. Two `.co` domains
  could not be read from the registry and still serve the same outlet; one
  domain is no longer registered. Each row's `notes` says which.

  `impersonated_outlet` carries the name the site gave itself when fetched,
  where it answered with one; `first_seen` is left empty, because the report
  gives no date per domain and a registration date is not a sighting.


### Changed

- **Papers With Code** now points at where it leads. Both
  `paperswithcode.com` and `paperswithcode.com/datasets` redirect to
  Hugging Face's papers page, seen from the maintainer's network and from
  this one. The row is now *Hugging Face — Daily Papers*, at
  `huggingface.co/papers`, and its note says where it came from.

### Removed

- **Papers With Code — Datasets.** The dataset catalogue it pointed to no
  longer exists at any address: its URL lands on the same papers page as
  the row above, and Hugging Face's own datasets are already in the
  catalogue. Kept, it would have been a second row for one page.

## [1.4.0] — 2026-11-16

### Added

- 196 business registers and registration authorities (`gleif:2026-11`), 67
  national human rights institutions (`ganhri:2026-11`) and 5 fact-checkers
  (`efcsn:2026-11`). 6,028 → 6,296 rows.

  **Registers.** The register a company is entered in is the first thing a
  due diligence check asks for, and the catalogue held 78. GLEIF's
  Registration Authorities List — the registers an LEI record may cite, v1.9
  of 2026-09-30 — names 1,181, of which 884 give a website, on 816 hosts, 605
  of them not in the catalogue. All 605 were fetched, over HTTPS only: the
  network this was run from makes no plain-HTTP requests, so a site that
  answers on `http://` alone was not read and is not in.

  414 answered, 43 of them only at the site's root because the path GLEIF
  gives is `404`. 285 stated the register's name or its keeper's, in English
  or in the local form GLEIF records. Every one of those was then read, and
  96 were refused:

  * 21 free-zone sites whose page sells company formation rather than
    publishing a register — the two that publish one, DMCC's and Dubai
    South's, are in;
  * 19 home pages of a ministry, a department or a government portal, which
    state the ministry's name and are not the register;
  * 17 that render too little text to read — under 300 characters;
  * 13 registers of people in a profession: doctors, dentists, midwives,
    lawyers, auditors. A register of persons is not a register of entities;
  * 12 that are something else: parish directories, a water information
    system, a land court, a register of universities, document-verification
    services, the UN Treaty Collection;
  * 12 on the page itself: a "page not found" served with `200`, a login
    form, a theme's placeholder heading, an address carrying a session or
    document id, an acronym with nothing beside it to confirm it, a
    department renamed since, an agency dissolved since;
  * 2 already in the catalogue under another domain — Kuwait's chamber of
    commerce and Malaysia's SSM.

  Five more landed on a host the catalogue already has. Reading the 129 that
  had *not* stated a name accepted 15 of them, each because the page's own
  title names the body: in Arabic, Hebrew or Japanese, or under a name GLEIF
  spells differently. That left 199, and the second reading below took out
  three more.

  Three of the addresses GLEIF publishes have changed hands. The ones listed
  for the Marshall Islands' Ministry of Finance and for the Bank of Sierra
  Leone serve gambling pages, and the one for Senegal's Trade Point
  redirects to a football-streaming site. All three answer `200` with a full
  page, and none states the name — which is the reason the rule exists.

  Each row is named as the subsection names its rows, `Country — Register`,
  carries its GLEIF RA code in `Note`, and has `Lingua` only where the text
  of the page and the language it declares agree; the rest are left empty.
  Review sample: 60 of 199, read as clean by the hand that ran the import —
  which the second reading showed was not the same as clean.

  **Human rights institutions.** GANHRI lists 119 members with their
  accreditation status; 108 link a website and 104 of those hosts were new.
  87 answered. 69 passed the first reading — 53 on the rule, 16 on reading a title in the
  institution's own language, such as "Pučka pravobraniteljica" or
  "Tiesībsargs". Refused on reading: Spain's entry, which links the Slovak
  centre's site; Moldova's, which serves a web server's default page;
  Malawi's, which links another network's page about the commission; and
  Timor-Leste's, whose heading is a theme's placeholder. The other 14 gave
  no name that could be confirmed, or too little text. The batch is small
  enough to have been read whole. After the second reading 67 are in, and
  `Diritti Umani & Giudiziario` goes from 34 rows to 101.

  **Fact-checkers.** EFCSN lists 62 verified members; 47 were already in by
  host. Of the 15 others, 4 more were in under another domain (dpa,
  Re:Baltica, Myth Detector, Viral Check), 4 showed a verification that had
  lapsed on the day it was read, and 2 could not be fetched. The directory
  gives Estonia as the country of two Georgian fact-checkers, so `Paese /
  Area` is filled only where the site does not contradict it.

  Not reading a page is not evidence against it: none of the 191 registers
  and 17 institutions that could not be fetched is recorded as dead. They
  are simply not in.

  **A second reading, and what it found.** The first reading was done by the
  hand that ran the import, which is one opinion. Before merge, 260 of the
  273 rows were fetched and read again by readers who had not seen the first
  pass; the other 13 could not be fetched that time. It found what the first
  had missed:

  * **Every GANHRI row said "accreditamento 200".** The import kept the
    directory's status and the HTTP status of the fetch under one key, and
    the second overwrote the first: 67 rows carried a response code where
    the note promised A or B. Nothing checks a `Note`. Each now carries the
    letter GANHRI's page gives — 58 A, 9 B.
  * **Mongolia's commission was at a hijacked domain.** The address GANHRI
    links still serves a copy of the commission's site frozen in 2018 under
    `/eng/`, which is what the first reading saw; the domain's root is an
    Indonesian gambling blog. The row is out. The commission's present site
    renders too little text to be read here, so it is not in either.
  * **Two bodies were already in the catalogue under another domain** —
    Türkiye's Capital Markets Board (`spk.gov.tr`) and Peru's SUNAT, whose
    existing row already names the RUC lookup. Both rows are out.
  * **Two genuine sites carry injected gambling links** in their own markup:
    Greece's national human rights commission and Umm Al Quwain's chamber of
    commerce. The bodies are who they say; the sites are compromised. Both
    rows are held out rather than added.
  * **Austria's GISA pointed at the City of Vienna's leaflet about it.** It
    now points at the register, `gisa.gv.at`.
  * **Ten rows carried the directory's wording where the site states
    another**: a Maltese name on a site that is only in English, a misspelt
    "Formalite des Enterprises", "Nur-Sultan" for a body whose own footer
    says Astana, a ministry Bhutan's site no longer names. Each now reads as
    the site does.

  Kept after being questioned: Denmark's and Italy's rows are a register
  service beside the row for the body that runs it, which this catalogue
  already does elsewhere.

- `scripts/name_check.py` — the rule a page has to pass before it becomes a
  row, as a module and a command: the acronym the name carries, every
  distinctive word of the name, or the name as the domain. Earlier imports
  applied this rule from a script that was never committed, so each one
  rewrote it. 41 tests, among them the hijacked domain and the wrong site
  above.

  A review of the module before merge found five ways it was looser or
  stricter than it claimed, each now fixed and tested: a bracketed qualifier
  was dropped from the name, so "Corporate Registry (Yukon)" passed on
  Alberta's page; any subdomain counted as "the domain"; text in comments
  and scripts counted as shown; an apostrophe ended a quoted attribute, so
  "Chambre de Commerce et d'Industrie" in a logo's `alt` was cut short; and
  `ł`, `ø` and `ı` were not folded.

- `scripts/stats.py` — counts both files and, with `--check`, fails when
  `README.md` states a different total, category count, coverage figure,
  number of unstamped rows, list of batches or watchlist size. It runs in the
  validation workflow, which now also triggers on `README.md`. `--release`
  compares `CITATION.cff` as well, and implies `--check`. 20 tests. The
  comparison runs both ways: a batch or category the README still lists
  after its last row has gone is reported too.

  Run against the README as `v1.3.0` left it, it found nothing: the figures
  written by hand for that release were all right. The check is for the
  next time.

### Changed

- `README.md` brought up to date after `v1.3.0`: the pinning example
  clones `v1.3.0` instead of `v0.5.1`; the validation section lists the
  watchlist address rule and describes the whole test suite (130 tests
  across `check_links.py`, `validate.py` and `sample_batch.py`) instead of
  "25 cases"; the repeated-host figures are re-measured (115 hosts, 9 nested
  pairs); and the link-check section says how findings are posted since
  `v1.3.0` — to issue #3, found by title, candidates and moved addresses in
  full, split into numbered comments, never from outside GitHub Actions.
- `CONTRIBUTING.md` names the recurring link-check issue by title, as the
  script finds it: the `link-check` label alone does not identify it, since
  #41 carries it too.

### Fixed

- The version links at the foot of this file stopped at `0.5.0`, and the one
  for `0.5.0` pointed at a tag that does not exist (the tag is `v0.5.0.0`).
  Every release from `0.1.0` to `1.3.0` now has a working compare link.

## [1.3.0] — 2026-11-10

### Added

- Two README sections. **Where the data comes from** names each directory a
  batch was drawn from, its terms, and what was taken — only the name of a
  body and its website's address. It flags the one set of terms that does
  not match this repository's licence: OpenSanctions licenses its data for
  non-commercial use, and 52 rows were identified through its index.
  **Legal notice and corrections** says what a watchlist classification is —
  an attribution to a dated document, not a finding about whoever holds the
  domain now — and how anyone, including a domain's current holder, can ask
  for a correction or removal.

### Changed

- Every watchlist row now cites the document that named its domain, with
  its date and its address. None had a link before, and 34 had no date.
  Each document was fetched and searched for each row's domain: Qurium's
  2022 Doppelganger report names 51 of the clones, DFRLab's 2024 article the
  other two; Bufalopedia's list of hoax sites, last updated 2020-05-05, names
  every one of the Italian and satire rows, and BUTAC's Black List five of
  them. BUTAC is no longer cited where its list does not name the domain: a
  citation that does not check out is worse than none.

- Nine domains carry a dated note on how they have changed since their
  source: three for sale or parked, and six registered again after the
  source's date — read from the public registry — for which the note says
  that the classification concerns the registration the source documented,
  not whoever holds the domain now.

- The data-problem issue template has an option for a domain that changed
  hands, so its current holder can say so.

- 149 of the 237 rows whose `Note` still said "verifica consigliata" — a
  working note from their import, "check before merging", that shipped —
  were checked and lost it. Each was fetched and had to state its own name
  on its own address: its acronym, *every* distinctive word of its name, or
  the whole name in its domain. A first pass that accepted a single word
  passed 178, among them names like "Business News" that any business site
  would match, so the rule was tightened; five more were refused on reading
  (a bot wall, a "Success!" placeholder, an error page, a repurposed domain,
  one unconfirmed). The other 88 keep the note, because it is still true:
  22 could not be read from this network, 9 have moved to another address,
  1 is a placeholder, and the rest did not state who they are. Of the 52
  `opensanctions:2026-08` rows, 21 are now confirmed at the authority's own
  site.

### Removed

- Seven rows from `disinfo_sources_master.csv` that were not domains: two
  associations (AIDAA, Associazione Agitalia), a company (Proto Group), two
  characters their own sources call fictional, and **two real people**, one
  labelled a "recurring source of hoaxes" and one a "known hoax author", each
  with `domain` set to `N/A`.

  The file is a list of domains. A person is not one, and naming a person in
  a public list of disinformation sources is processing their personal data
  and making a claim about them that a domain watchlist has no need to make
  — under the GDPR and, for a claim like that, under Italian defamation law.
  The associations carried the same kind of label, sourced only to
  "BUTAC/Bufalopedia" with no link. 114 → 107 rows.

  `scripts/validate.py` now rejects any `domain` that is not an address — a
  domain, or an account or section on a platform — so a name cannot come
  back in. CONTRIBUTING.md says why. Writing that rule found four more rows
  that are not plain domains: three platform accounts and a column on
  `newyorker.com`. None is a person, three are declared satire; they stay
  until someone decides otherwise.

- Four watchlist domains that now serve someone else's content, so that a
  label from 2020 would name a stranger: `liberogiornale.com` (an Indonesian
  internet blog), `worldnewsdailyreport.com` (redirects to a Québec site on
  social-assistance rights), `empiresports.co` (a sports content farm with a
  betting affiliate link) and `newsexaminer.net` (celebrity net-worth
  articles). Checked 2026-11-10. 107 → 103 rows.

### Fixed

- The monthly link check's report now reaches its issue whole, and the right
  issue.

  **The right issue.** The October and November runs commented on #41, the
  redirect list, instead of #3: the script posted to the newest open issue
  labelled `link-check`, and #41 carried the label too. The month-to-month
  record that #3 exists to keep was split across two issues without anyone
  deciding it. The issue is now found by its title.

  **Whole.** Each run's comment was cut at GitHub's size limit wherever it
  fell. That was always inside the anti-bot list, which came before the
  redirect section, so the redirect check added in v1.1.0 never once
  reached the issue. Removal candidates and redirects now come first and are
  always listed in full; the inconclusive buckets are counted in full and
  list 20 entries each, pointing to the job summary for the rest.

  The first version of this fix shortened the inconclusive lists until the
  report fitted one comment. A test at November's real volume showed it
  could not: 59 candidates and about 240 redirects alone came to 67,615
  characters, so the last-resort truncation would have dropped some of them
  — the same failure, one step later. The report is now split across
  comments between entries, never inside one, with each continuation
  numbered. November's run would have been two comments.

  Three identical failures are now described once ("3 attempts: HTTP 404 …"),
  which loses nothing and shortens every entry by two thirds. The job
  summary, which GitHub discards whole above 1 MiB, is checked against that
  limit too; the full report is about 480 KB today.

  And the script now posts only from GitHub Actions. It used to post wherever
  it found a `GITHUB_TOKEN`, which many machines carry for other tools: a
  local smoke test of this very change posted a test report to #3 that way.
  It was deleted within a minute. A token, a repository *and*
  `GITHUB_ACTIONS=true` are now required, which the workflow sets on its own.
  21 new tests, 103 → 124.

## [1.2.0] — 2026-11-09

### Added

- 78 national and regional intellectual property offices (`wipo:2026-11`),
  from the WIPO Directory of IP Offices, and 66 Financial Intelligence Units
  (`egmont:2026-11`), from the Egmont Group's member list. 5,887 → 6,031 rows.

  A patent and trademark register and the national FIU are two of the first
  places a due diligence analyst looks. The catalogue held 25 IP offices, and
  40 of the 177 Egmont members' sites — many of those as the central bank
  that houses the unit, which is left as it is.

  WIPO's directory gives one page per country; Egmont embeds its members as
  JSON. Of 196 countries and 186 members, 285 candidates remained after
  dropping copyright offices — a register of works is not a register of
  owners — and every host already in the catalogue. All 285 were fetched.

  A page passed if it stated the body's name, its acronym, or its kind on the
  right country's domain; a ministry whose title says "Ministry of Finance"
  does not pass for the FIU it houses. Every page that passed was then read
  by hand, and that reading went both ways. It refused 14 the rule had
  accepted — an error page served with `200`, a server's default "IIS Windows
  Server" page, `(KG)` matching `.kg`, a foreign ministry's home page standing
  in for Cook Islands' IP office, an Anguillan regulator's page that never
  names the unit the row would have claimed. And it accepted 24 the rule had
  refused, nearly all for saying who they were in a language the word lists
  did not cover: "Завод за интелектуалну својину", "Rahapesu Andmebüroo",
  "Hvidvasksekretariatet". Each decision is recorded with its reason in the
  import script.

  Both batches were then **rejected on their review samples**, and accepted
  only on the third and second reading respectively:

  * The `Lingua` column trusted `<html lang>`. Bangladesh's patent office
    declares `en` and is written in Bengali; Lebanon's ministry declares `ar`
    on its English page; San Marino's office declares `it` on its `/en/`
    pages. The cross-check by stopwords only knew Latin-script languages, and
    the requests had carried `Accept-Language: en,fr,es`, so a server that
    negotiates answered in French and the check measured the request. Now
    the script of the text decides first, then a language segment in the
    address, then the declaration — unless the text contradicts it — with no
    language preference sent. 10 rows changed.
  * The `Note` said "brevetti, marchi, disegni" of every IP office. Andorra's
    registers trademarks only, because Andorra grants no patents. The note
    now says only what was verified: that WIPO lists the body as the
    country's IP office.
  * Four rows carried the directory's name where the site states another:
    Guernsey's unit is now the Financial Intelligence Unit, not the Service;
    BOIP is the Benelux *Office*, not Organization, for Intellectual Property.

  Samples: 60 of 78 and 60 of 66, both clean after the fixes, which were
  applied to every row rather than to the ones the sample happened to show.

  Not taken, 141 in all, and why: 85 could not be fetched from this network
  at all (a bot wall, a TLS error, a refused connection); 34 answered but did
  not say who they were — a government portal's home page, or a site that
  renders only in the browser, as the Philippines' and Thailand's IP offices
  do; 14 were refused on reading, as above; 5 had moved to an unrelated host
  or a bot-protection service; 3 were placeholders. Not reading a page is not
  evidence against it, so none of these is recorded as dead — they are simply
  not in.

### Removed

- Three sources whose sites say they are gone, each approved individually.
  Each was `404` in the September, October and November runs and `404` again
  from an independent network in October and November, with the control
  probe passing every time — the rule this repository adopted after `v0.5.0`
  (#3). Before deleting, each was also searched for a successor address,
  which the rule does not require and which saved the fourth (see Fixed).

  **Reply All** — the podcast ended in 2022 and Gimlet's show page is gone.
  **Libya Prospect** — the site and its feed are both `404`.
  **Roar Media LK** — `roar.media` is `404`; what remains is a static archive
  whose newest item is from February 2024, which is not an ongoing source.

### Fixed

- **NRK Beta** was one of four rows that qualified for removal, and is alive.
  `nrk.no/beta` is `404` because the blog lives at `nrkbeta.no`, whose feed
  carries items up to 28 October 2026. The row now points there. The removal
  rule judges an address; a source can outlive one, and only looking for it
  shows which.

## [1.1.0] — 2026-09-24

### Added

- 538 Italian sources (`ricerca.it:2026-09`), from a proposed file of 1,000.

  The file arrived with the right columns, valid macro-categories, no
  duplicate URLs — and template-generated addresses. `comune.<city>.it`,
  `prefettura.it/<city>`, `ordineavvocati<city>.it`, `<city>today.it`. It
  works for Torino and Treviso and fails for Padova and Verona, which are
  called PadovaOggi and VeronaSera. Three of its own subsection names said
  "(verificare dominio)".

  All 1,000 were fetched. 666 had a page that said it was the thing the row
  claimed; 40 answered as something else; **108 "Prefetture" rows resolved to
  a single national landing page** — one title, one body of 14,280
  characters, one final URL between them.

  Two rows were refused outright: `confindustriadigitale.it` now redirects to
  an online-casino affiliate page and `confindustriaveneto.it` to a
  pet-products one. Both are lapsed domains of real trade associations, and
  both answer `200`.

  The first 592-row import was then **rejected whole** by the rule in
  CONTRIBUTING.md, because its 60-row sample contained one defect: "Bologna
  Notizie 24" pointing at `zic.it`, a real Bolognese outlet that is called
  Zeroincondotta. The name was invented. Looking past the sample found two
  more — "La Provincia di Sondrio" paired with Valtellina News, and a radio
  station whose site says "New website coming soon".

  So the filter was rebuilt. The first one asked whether the *page* was
  right, by looking for a word from the name anywhere in the body — which
  passes any Bologna outlet for anything named "Bologna". The second asks
  whether the page, or its address, **states the name**: `og:site_name`,
  `<h1>`, the title where there is no `og:site_name`, or the URL itself. A
  generic "Home" is fine when the domain carries the name; a perfect title is
  not enough when neither says it.

  That gate passed 607 of the 666, and the batch's new sample of 60 is clean.
  With a clean sample of 60 the true defect rate is under roughly 5% at 95%
  confidence — worth stating plainly rather than implying the batch is
  spotless.

  The 57 subsections the file proposed were not taken; the rows were folded
  into 19 the catalogue already has, which keeps the taxonomy at 66 blocks.
  74 rows were left out for having nowhere honest to go: the catalogue has no
  education subsection, and filing universities under "AI, LLM & Ricerca
  Scientifica", which holds LLM APIs and coding tools, would repeat the
  mislabelling fixed last week.

- `scripts/check_links.py` now reports where a URL lands, not only whether it
  answered.

  Every rule in that script asks whether a request succeeded. None asked
  where. A URL that has been retargeted answers `200`, so it was reported
  healthy every month: RNZ's catalogued Pacific address had redirected to
  another section, and the Tanzania chamber's lapsed domain redirected to an
  online-gambling site. Both were found by hand, one of them by accident.

  A sweep over all 6,440 catalogued URLs found **208** in that state — about
  4% of the catalogue — which is why this is now part of the monthly run
  rather than something someone notices. They are listed in #41.

  Most redirects mean nothing, and saying so is most of the work: a scheme
  upgrade, a `www.`, a trailing slash, an `index.html`, a language prefix, a
  subdomain, one more path segment. `landing_kind()` returns those as "". What
  survives is a different host, a different section, or a deep page falling
  back to a home page.

  For an `RSS Feed` cell the test is stricter: the body must be a feed *with
  entries*. A valid empty feed passes every other check in the file, which is
  how El Espectador's cell would have been "repaired" with the site's default
  WordPress comments feed.

  **None of these is a removal candidate**, and a test asserts it: a page that
  moved is a stale cell, not a dead source. Writing that test found a real
  defect — a run where nothing failed and something had moved would have
  printed "No problems found this run" and posted nothing.

- `scripts/validate.py` warns when a row's `Paese / Area` disagrees with the
  place its `Note` opens with.

  Four wrong country codes turned up this month, and the format check
  accepted every one of them, correctly: `SD` for three South Sudanese
  outlets, `BZ` — Belize — for a South Tyrol paper, `BE` — Belgium — for a
  Belarusian one, where `lang="be"` had been copied from the language tag,
  and `MX` for the Albuquerque Journal, from "New Mexico". All four are valid
  ISO 3166 codes in a column that accepts ISO 3166 codes. Nothing in the row
  is malformed; the only thing that disagrees is the prose beside it.

  The first attempt learned the place names from the catalogue itself and was
  useless: "Sud Sudan" appeared three times, all three coded `SD`, so the
  dictionary learned that "Sud Sudan" means Sudan. A systematic error teaches
  itself, and a one-off — "Bielorussia" appeared once — never reaches a
  threshold. So `PLACE_COUNTRY` is written out, independently of the data.

  Only the phrase a `Note` opens with is read, which is what keeps `Guinea`
  inside "Papua Nuova Guinea" and `Sudan` inside "Sud Sudan" from being read
  as those countries. Cities are deliberately not in the map: a note opening
  with a city gives a location, not a country, and "Berlino" on an EU think
  tank is not a mistake about Germany.

  Run against the catalogue as it stood this morning, it finds four of the
  six wrong codes. It is a warning, not an error: this catalogue files some
  sources by subject rather than by publisher — 38 North is a US think tank
  writing about North Korea, DVB is Oslo-based and writes about Burma — and
  those are indistinguishable from a mistake without reading the row. Six of
  the seven it currently prints are exactly that.

- 29 Media Ownership Monitor country projects (`mom:2026-09`). Reporters
  Without Borders documents who owns the media in a given country —
  ownership structures, concentration, and the political and business ties
  behind them — which is the background a disinformation watchlist is read
  against. All 29 were fetched: each answered 200 with an 18–39 KB country
  report whose `<title>` names the country.

- 24 public-sector and research-network CERTs from FIRST (`first:2026-09`,
  continuing the batch that added the 40 national ones).

  The measurement matters more than the 24 rows. FIRST has 883 member teams.
  83 were already catalogued and 79 list no usable website; of the 721 left,
  **511 are private corporate teams whose listed site is a company home page**.
  Membership in FIRST is a fact about a team, not a publication: a CSIRT that
  answers incidents for its own employer is not a source.

  Filtering on "has a live feed" does not separate them — 73 of those teams
  have one, and most are consultancy marketing blogs. What separates them is
  who they publish for. What is left are government CERTs (national, regional,
  police, military) and the CERTs of national research and education networks.
  Campus CERTs are excluded on the same reasoning as the corporate ones: a
  university's IT security page serves that campus.

  Two rows are annotated rather than dropped because their sites render
  client-side and a plain fetch cannot read what they publish (ETHIO-CERT,
  NCSA Q-CERT), and one because it answers 403 to automated clients after
  having answered once today (NCSC NZ). Identity is what was verified — a
  government domain serving the team's own name — and the rendering method
  is a property of the site, not evidence of absence.

- DOAJ as a single row (`doaj:2026-09`), not as 23,452 journals. The
  directory is the source you consult; importing its contents would multiply
  this catalogue more than fourfold with entries that are not OSINT sources
  individually. Its front page answers 403 to automated clients, so the
  public API was used to confirm the service and its size.

### Changed

- The two SIPRI rows are **not** duplicates and were renamed rather than
  merged. `/databases` indexes nine databases; `/databases/armstransfers` is
  one of them. Only the names were wrong — the institute's full name sat on a
  single database while a vaguer one sat on the index — so they are now
  `SIPRI — Databases` and `SIPRI — Arms Transfers Database`, and the index's
  note says what the index holds instead of naming one of the nine.

- Seven `Note` cells record a condition the monthly run measured and a reader
  would otherwise mistake for a dead source: five servers with an incomplete
  TLS certificate chain (EG-CERT, NCSIRT Mongolia, Службен весник, Central
  Bank of Seychelles, Legal Affairs Bahrain) and two that answer `200` with an
  empty body to non-browser clients (the Tunisian and Angolan chambers of
  commerce).

### Removed

- **Camera di Commercio — Tanzania**, whose domain has been taken over.
  `tccia.com` resolves to Cloudflare and redirects in two hops to
  `cintatogelaman.com`, an Indonesian online-gambling site. The chamber let
  the domain lapse and someone else registered it.

  This is not a source that went quiet. It is a catalogued URL that actively
  sends a reader somewhere else, in a dataset used for due diligence, and it
  answers `200` — so the monthly link check would have called it healthy
  indefinitely. `tccia.or.tz` resolves but serves an empty directory listing,
  so there is no verified replacement to point the row at.

- Two duplicate rows, each confirmed by fetching the pages rather than by
  comparing cells, and each approved individually — the rule this repository
  adopted after `v0.5.0` removed 21 sources on a script's say-so, at least
  three of which were alive.

  **Radio New Zealand Pacific**, whose URL redirects to `/news/pacific`, while
  the surviving **RNZ Pacific** row points at the page actually titled "RNZ
  Pacific" and carries the feed, the language and the country. One service
  under two names — and because the stale URL redirects with a `200`, the
  monthly link check would never have reported it.

  **Eurobarometer** under Geopolitics, whose URL and the surviving row's
  returned **byte-identical documents**: md5 `6a1fd451a80c75f60c763c1f7d292ad7`,
  2,171 bytes, `<base href="/eurobarometer/">`. The site is a single-page app,
  so every path under it serves the same shell and the routing happens in the
  browser; the deep link does not exist server-side. The surviving row, under
  Surveys where a survey programme belongs, now carries the address that
  actually serves it.

### Fixed

- 5 of the 16 `RSS Feed` cells that answer `200` and serve no feed (#41).

  TV Rain's feed moved with the channel from `.ru` to `.tv`; CiberCuba,
  Tunisie Numérique and La Gazzetta del Mezzogiorno had simply moved theirs;
  El Espectador's only working feed is now the one it publishes for Google
  Discover, its general one having become the site's default WordPress
  comments feed — valid XML, no entries.

  Each replacement was accepted by `check_links.feed_like()`, the
  repository's own rule, so a cell repaired here is one the monthly run will
  not flag next month. Then each was checked again for whose articles it
  actually carries, which is not the same question.

  That second check earned its keep. `lidovky.cz` advertises a feed, that
  feed parses, and it is **iDNES.cz's** — the publisher points its sister
  title's feed from Lidovky's own page, and every link in it goes to
  `idnes.cz`. Taking it would have filed one paper's articles under another's
  name. The cell keeps its dead address and a note saying why.

  The other 10 have no feed to find: Brookings, ISEAS, RedHotCyber,
  Osservatorio Balcani, Nómada, El Punt Avui, Taiwan News, Avvenire and
  Noticias Caracol advertise none that carries entries, and Prachatai timed
  out from this network.

- **The Irish News**, published in Belfast, was filed `IE`. Northern Ireland
  is in the United Kingdom, and the catalogue already codes the Belfast
  Telegraph and NISRA `GB`. Found by the new check on its first run.

- The regional subsections now mean the country, as they were always meant to.

  `Italia` held 12 rows that are not Italian: five Romanian outlets
  (Digi24, G4Media, HotNews, Libertatea, ProTV), two Ukrainian (Euromaidan
  Press, Hromadske), a Swiss-Italian daily, ITV News, the Vatican's
  Osservatore Romano, the EU-wide EUnews — and Kumu, which is not a
  newspaper at all but a relationship-mapping tool, now filed with Gephi and
  Maltego under OSINT tools.

  The subsection had drifted into meaning "Italian-language", which is why
  Corriere del Ticino and Osservatore Romano looked at home there while
  ProTV Romania did not.

- Two more misfilings, found by checking every regional subsection against
  the countries of the rows in it: SIC Notícias, a Portuguese broadcaster,
  sat under Latin America; Doğruluk Payı, a Turkish fact-checker, sat under
  Western Europe rather than with Turkey's other 11 rows.

- Two country codes that read as a country and were not. **Nasha Niva**, the
  Belarusian paper, was filed `BE` — Belgium; the site declares `lang="be"`,
  so a language code had been copied into the country column, and the
  language it names is now recorded where it belongs. **Albuquerque Journal**
  was filed `MX`, from "New Mexico".

  That is the third instance this month of a plausible two-letter code
  filing a source under the wrong country, after `SD`/`SS` and Salto.bz
  under Belize. Nothing checks these: every one of them is a valid ISO code,
  so the validator is right to accept it.

- 43 `RSS Feed` cells that return 404 now point at a feed confirmed to carry
  items. No row was added or removed.

  The 2026-09-15 link check reported 92 removal candidates. 87 of them are
  feed addresses, and 83 of those sit on a row whose own `URL` answered
  normally in the same run — the source is alive and only its feed moved.
  FrontPage Africa is the clearest case: the feed still pointed at `fpa.news`
  while the paper had moved to `frontpageafricaonline.com`.

  A replacement is accepted only if it parses as RSS or Atom **and carries at
  least one item**. That second condition is not pedantry: El Espectador's
  stale cell would otherwise have been "repaired" with the site's default
  WordPress *comments* feed, which returns `200`, is valid XML, and is empty.

  The remaining 44 keep their dead address rather than being blanked. 4 sit
  behind sites that answer `403` to this network (AFP, Sky News, Ouest
  France, NRK Beta) and 1 behind a redirect this fetcher did not follow
  (Tages-Anzeiger), 1 is on a site that is itself 404 (Libya Prospect), and
  for 38 no feed could be found at any address the site advertises or that
  its publisher's platform normally uses. "I could not
  find one" is not "there is none", and blanking the cell would assert the
  second while having only established the first.

- Four wrong country codes. Eye Radio, Radio Tamazuj and Sudans Post are
  South Sudanese and were filed under `SD`; Salto.bz is a bilingual South
  Tyrol paper filed under `BZ`, which is Belize and holds five genuine
  Belizean sources.

- Nine rows reclassified.

  The Federal Reserve, the ECB, the Bundesbank and Banca d'Italia sat under
  `Settori Specifici / Finanza, Economia & Business` while the other 165
  central banks sit under `Statistiche & Dati Macroeconomici / Banche
  Centrali & Autorità Monetarie`, so filtering that subsection missed four of
  the most consequential ones. Banco de España was further out still, under a
  *media* macro-category, as was Garante Privacy; Chile's Consejo para la
  Transparencia sat under `AML, Sanzioni & PEP`. Both authorities join the
  data-protection register.

  Two more came from the validator's nesting warnings: BBC Science &
  Environment was filed under Eastern Europe, RFI Afrique under investigative
  journalism.

## [1.0.0] — 2026-09-15

### Added

- `scripts/sample_batch.py`, which draws the review sample for one batch of
  imported sources, and the acceptance rule to go with it in
  `CONTRIBUTING.md`.

  It replaces reading every imported row, which is what the first two imports
  got and what stops being possible past a few hundred rows. A batch is now
  accepted on a sample instead — and **rejected whole if the sample turns up a
  single defect**, rather than repaired row by row. The directory that produced
  a bad row produced the ones nobody read, so fixing only what was seen leaves
  the rest and buys false confidence.

  Two properties make that honest rather than a formality. The draw is seeded
  from the batch id, so it is a function of the batch and not of when it was
  asked for: nobody can re-roll until the sample looks clean, and a second
  reviewer sees exactly the rows the first one saw. And a batch smaller than
  the sample size is returned whole, so a small import is never signed off on a
  partial read.

  The threshold is zero defects in 60 rows, which by the rule of three puts the
  true defect rate under about 5% with 95% confidence. That is the honest
  reading, and `CONTRIBUTING.md` states it that way rather than implying a
  clean sample means a clean batch. A single defect already weakens it to
  roughly 8% — and every defect found in this catalogue so far was one no
  reviewer would knowingly accept, so there is no sensible number to tolerate.

  What counts as a defect is deliberately narrow and matches the rules already
  in `CONTRIBUTING.md`: the URL does not identify the source it claims to be,
  the row duplicates one already present, or a field carries an unverified
  value. A source the reviewer would not personally have chosen is not a
  defect — that belongs to the directory's inclusion criteria, settled before
  importing.

  Writing the tests caught a real defect in the sampler: an empty batch id
  matched every unstamped row, so `--batch ""` would have presented the
  thousands of rows that predate the `Provenienza` column as a single import
  to sign off on.
- Three sources, each fetched and identified before being added:
  **Centre for Information Resilience** (`info-res.org`), **The Dial**
  (`thedial.world`) and **OsintCat** (`osintcat.net`).

  The first two come from chasing the bookmark candidates that `v0.5.1`
  recorded as unverifiable. Six of those domains turned out not to be
  blocked but simply gone — no DNS records at all, from two independent
  resolvers — because the organisations had moved. Three of the six were
  already in the catalogue under their working domains all along:
  **GITOC — Global Organized Crime Index** (`ocindex.net`), **CENOZO**
  (`cenozo.org`) and **Rise Project** (`riseproject.ro`), so the
  bookmarks were stale, not the catalogue.

  **La Lista** was dropped, and is the reason identity is checked rather
  than assumed: `lalista.com` resolves, answers `200`, and carries the
  title "La Lista" — but its own description reads "specialists in
  Italian weddings". Matching a name is not identifying a source. No
  substitute domain for it, or for `direktoro.media`, could be
  confirmed, so both stay out.

  `Lingua` and `Paese / Area` are filled only from a signal on the page.
  Centre for Information Resilience declares no `<html lang>` and sits on
  a generic TLD, so both are empty for it rather than inferred from where
  the organisation is based.

- **24 national statistics offices**, closing most of the gap in
  `Istituti di Statistica Nazionali`. The subsection covered 156 of the 193 UN
  member states and now covers 180.

  The starting list was wrong in one place and worth saying so: Italy was
  counted as missing, but **ISTAT has been in the catalogue all along**,
  filed under `Istituzioni, Trasparenza & Open Government`. That is a
  classification question, not a gap, and it leaves 36 real ones.

  Every row was fetched and read before being added — not for a `200`, but
  for the name the page gives itself. Six of the URLs the UNSD directory
  supplies failed exactly that test:

  | Country | URL in the directory | What it actually serves |
  |---|---|---|
  | Marshall Islands | `rmiembassyus.org` | the embassy in Washington |
  | Haiti | `ihsi.ht` | redirects to `znaki.fm`, an unrelated domain |
  | Nauru, Tonga, Tuvalu, Vanuatu | `spc.int/prism/…` | one shared regional page — the same document for all four |

  All six answered `200` with a full page. A liveness check would have admitted
  every one of them, and the four Pacific entries would have become four rows
  pointing at the same document.

  A working URL was found for all six, so none of the countries was lost:
  Haiti's IHSI at `ihsi.gouv.ht`, the Marshall Islands' EPPSO at
  `rmieppso.org`, and the four Pacific offices on their own domains —
  `stats.gov.nr`, `tongastats.gov.to`, `stats.gov.tv` and `vnso.gov.vu`.

  `Provenienza` distinguishes where each URL came from, because the two
  directories used are not equally reliable and their yield should be
  measured separately: `unsd:2026-09` (8 rows) for the UNSD directory of
  national statistical offices, `wikipedia.nso:2026-09` (12) for the
  Wikipedia list, and **empty** for the four found by hand, as
  `CONTRIBUTING.md` prescribes for entries added one at a time. UNSD is the
  official source and was tried first; it is also the one carrying all six
  misidentifications above, which is the sort of thing the column exists to
  record.

  **Twelve countries are still missing, and none of them were guessed at.**
  Eritrea and North Korea have no published site at all. Bahrain, Costa Rica,
  Ethiopia, Iran, Lithuania, Palau, South Sudan, Sudan, Eswatini and Venezuela
  have a URL that could not be verified from here — DNS `SERVFAIL`, a
  Cloudflare challenge, an empty page, or a blocked egress — and a source that
  cannot be identified does not get added on the strength of a plausible name.
  Italy is the classification question above.

  Two rows carry a caveat in `Note` rather than being quietly dropped: Kenya's
  KNBS and Vanuatu's VBoS serve an incomplete TLS certificate chain, so the
  monthly check will report them as `tls_error`. `CONTRIBUTING.md` already
  says a TLS error is never grounds for removal; this makes the reason legible
  before someone acts on the report.

  Both batches are under the sample size, so `scripts/sample_batch.py` returns
  them whole and the sample *is* the full review — which is why a batch this
  small was chosen first. `README.md`'s counts were recomputed from the file:
  5,145 sources, `Statistiche & Dati Macroeconomici` 396, and
  `Fact-Checking & Disinformazione` corrected to 113, which had been left at
  116 after the duplicate removals. `Lingua` coverage ticks from 81% to 82%:
  every new row declares one.

- **29 investigative newsrooms from the OCCRP network**, in
  `Giornalismo Investigativo` — the first batch drawn from a professional
  network rather than an institutional register.

  The plan for growing this catalogue says to *measure* a network's yield
  before working it, instead of assuming one. Measured, OCCRP's global
  network page lists **75 organisations, of which the catalogue already held
  45** — a 40% yield, close to the IFCN pilot's 54% (79 of 146). The
  overlap is itself worth knowing: it says the existing hand-curated
  coverage of investigative journalism was already good, and that the value
  of the network is the tail, not the middle.

  30 candidates were left. **One was rejected**: the Belarusian
  Investigative Center (`investigatebel.org`) answers a Cloudflare challenge
  rather than a page, so its identity could not be confirmed from here. It
  is a blocked read, not a dead site, and it is left out rather than
  admitted on the strength of the directory's word.

  The other 29 were each fetched and read. Where the network's link pointed
  at a section — `/en/`, `/ro/`, an `about` page — the row records the
  homepage that section resolves to, verified separately. `Lingua` comes
  from the page and not from the country: four sites declare an `<html lang>`
  their own content contradicts (an Albanian outlet declaring `en`, a Syrian
  one declaring `en-US`, a Georgian one declaring the non-existent code
  `ge`), so the declared value was used only where the content agreed with
  it. A second language is recorded only where that version was fetched and
  found to exist — nine of the twenty-nine.

  19 of the 29 rows carry a feed, each one requested and confirmed to return
  a feed rather than a page — which caught a near-miss: the feed one site
  advertises in its `<head>` is a WordPress *page* comment feed, not the
  site feed, and only the fetch tells them apart. The site feed was found
  and verified separately. The 29 rows span 23 countries, fifteen of them
  places `Giornalismo Investigativo` had no outlet for at all — Albania,
  Austria, Azerbaijan, Bosnia, Belarus, Cyprus, Georgia, Ghana, Moldova,
  Malta, Papua New Guinea, the Solomon Islands, Syria, Togo and Kosovo.

  Batch `occrp:2026-09`. At 29 rows it sits under the sample size, so
  `scripts/sample_batch.py` returns it whole and the sample is again the
  full review — zero defects.

- **Two more networks measured, neither imported yet**, because the point of
  measuring first is to know what a batch is worth before committing to it.

  | Network | Listed | Already catalogued | Candidates | Yield |
  |---|---:|---:|---:|---:|
  | OCCRP | 75 | 45 | 30 | 40% |
  | FIRST.org | 878 | — | 83 | 9% |
  | GIJN | — | — | — | not reachable |

  **FIRST.org's 878 member teams are mostly private.** 489 declare a
  commercial, industrial, financial, ISP or vendor constituency and 286
  serve only their own host organisation, so the headline number is not the
  yield: the part that belongs in an OSINT catalogue is the national CERTs,
  and FIRST's own metadata does not label them. Filtering on a governmental
  host organisation with an external constituency leaves 91, of which 8 are
  already catalogued — **83 candidates, a 9% yield**, and the filter still
  admits a few corporate teams that a review would have to remove. That is a
  workable batch, but a separate one.

  **GIJN could not be measured at all.** Every path on `gijn.org` — the
  member list, the API, even `robots.txt` — answers `403` from this network,
  so there is nothing to report except that. Recording it as unmeasured is
  the point: an estimate here would be exactly the invented number the plan
  was written to avoid.

- **40 national CERT and CSIRT teams** from the FIRST.org directory, in
  `Threat Intelligence & Cybersecurity`, as batch `first:2026-09`.

  **The measured yield was 83 candidates; 40 survived being read.** That gap
  is the finding, not a disappointment: a filter measured on metadata counts
  rows that *look* like national CERTs, and the previous entry said as much —
  "the filter still admits a few corporate teams that a review would have to
  remove". It admitted more than a few, and in a shape metadata could not
  show.

  FIRST publishes a host organisation and a constituency type for each of its
  883 member teams, and both are self-declared. Filtering on a governmental
  host with an external constituency is the best either field supports, and it
  still lets through a vendor (`cyberteq.com`, a commercial security firm
  listed under "Ghana Cybersecurity Authority"), a state telecom operator's
  own CSIRT, a public-procurement authority, and several teams whose declared
  "website" is not the team's page at all but their parent ministry's front
  door — Costa Rica's `micitt.go.cr`, Ukraine's `mod.gov.ua`, Singapore's
  `tech.gov.sg`, Bangladesh's `bppa.gov.bd`. Each of those answers `200` with
  a real government page. **Only reading them separates a CERT from the
  ministry that houses one.**

  So the rule applied here is the identity rule, sharpened for this batch:
  **the page has to identify the CERT, not merely its parent.** 8 candidates
  failed it outright, and 33 could not be read at all — Cloudflare and Akamai
  challenges (`ccb.belgium.be`, `nksc.lt`, `csirt.gob.cl`, `ccn-cert.cni.es`),
  DNS or TLS failures (`aecert.ae`, `cirt.org.bw`, `cicert.ci`, `cert.gov.ng`),
  a 160-byte empty page (`cert.dga.gov.ge`), a stale redirect into a 404
  (INCIBE-CERT). They are blocked reads, not dead sites, and none of them is
  in this batch. **CISA** is the one rescued from that group: a second fetch
  through a different path returned the page, which calls itself "America's
  Cyber Defense Agency".

  Two rows are deliberately not national and say so in `Note`: **CERT RS**
  serves Republika Srpska rather than Bosnia and Herzegovina as a state, and
  **Cyberzaintza** is the Basque Country's agency. Both are official and
  public, both carry an ISO 3166-2 code in `Paese / Area` — `BA-SRP`,
  `ES-Euskadi` — rather than being filed as if they covered a country.

  Two more carry a caveat for the same reason the TLS ones did in
  `unsd:2026-09`: `cert.gov.ua` and `cert.gov.kz` serve a JavaScript shell of
  a couple of kilobytes whose `<title>` is the only thing identifying them.
  That is enough to catalogue and worth writing down before a future link
  check reports them as thin.

  11 of the 40 advertise a feed, each one fetched and confirmed to return a
  feed rather than a page. Cyprus's is `?format=feed&type=rss`, which the site
  prints with `&amp;` in its own `<head>` — copied verbatim it would be wrong,
  so it is stored decoded.

  `CSIRT Italia` sits on `acn.gov.it`, a host the catalogue already carries
  for the agency itself. It is a distinct service rather than a second row for
  one thing, and the new nesting warning agrees: the run reports the same 11
  pairs as before this batch, none of them new.

- **12 central banks, and a correction worth more than the additions**, in
  `Banche Centrali & Autorità Monetarie`. Coverage goes from **143 of the 193
  UN member states to 173** — and only 12 of those 30 came from new rows.

  The subsection looked as though it were missing 50 countries. It was missing
  far fewer, and the difference is entirely in how the existing rows were
  written.

  **Eighteen countries were already covered by a row that named one of them.**
  Three currency unions share a single central bank, and each was filed under a
  single member: the BCEAO under `SN`, the BEAC under `CM`, the Eastern
  Caribbean Central Bank under `Caraibi`. Their `Paese / Area` now lists every
  member state, taken from each bank's own site rather than from memory —
  BCEAO's own *États membres* page names all eight, BEAC's *la BEAC* page all
  six, ECCB's home page all eight including Anguilla and Montserrat.

  **The Bank of South Sudan was filed under `SD`.** Its own `Note` read
  "South Sudan", so the country code was the error, not the row. That one
  character was hiding a real gap: with South Sudan's bank standing in for
  Sudan, **Sudan's own central bank looked catalogued and was not**. It is now
  in, at `cbos.gov.sd`.

  That was found by the canonical-URL check added in the previous entry, on its
  first real use: the new row for South Sudan collided with the existing one,
  which comparing URLs verbatim would have missed only if the two had been
  spelled differently — and would have let through as two rows. Instead
  `validate.py` failed the run and named both lines.

  **Twenty countries remain outside, and every one is accounted for.** Ten have
  no central bank at all — Andorra, Kiribati, Liechtenstein, Marshall Islands,
  Micronesia, Monaco, Nauru, Palau, Panama, Tuvalu all use another country's
  currency, which the list of central banks states explicitly. Four are
  catalogued elsewhere and are a classification question rather than a gap:
  the Bundesbank, Banca d'Italia and the Federal Reserve sit under
  `Finanza, Economia & Business`, and **Banco de España under a *media*
  category**, `Europa Occidentale`. Those four rows are left where they are;
  moving a row is a different decision from adding one. The last six —
  Iran, Lebanon, North Korea, Sierra Leone, Yemen, Zimbabwe — have a URL that
  could not be verified from here: a Radware captcha on `rbz.co.zw`, a
  Cloudflare challenge on `bdl.gov.lb`, DNS failures on the rest, and nothing
  published at all for North Korea.

  Provenance splits three ways because the URLs did: `bis:2026-09` (4) from the
  BIS list of member central banks, `wikipedia.cb:2026-09` (6) from the
  external links of each bank's Wikipedia article, and empty for the two found
  by hand. No single directory covers this ground — BIS has 63 members and
  stops there, and the Wikipedia list of central banks carries names and
  currencies but no websites at all.

  One thing this batch did **not** fix, and is worth recording: three South
  Sudanese outlets — Eye Radio, Radio Tamazuj, Sudans Post — are also filed
  under `SD`. That is the same error in a different subsection, and belongs to
  whoever works the media rows next.

- **Five national chambers of commerce** — Azerbaijan, Bangladesh, Cambodia,
  Indonesia and South Korea — and the finding that this subsection is **not
  the enumerable register the growth plan assumed it was.**

  The plan grouped chambers of commerce with statistics offices and central
  banks as a category that "has by nature one entry per country", where "the
  expected number is known in advance, so completeness is measurable". For the
  first two that held: the UN Statistics Division publishes a directory, the
  BIS publishes one, and both could be read. **For chambers there is no such
  list reachable from here**, and four attempts is enough to say so rather
  than keep looking:

  | Directory | What it gives |
  |---|---|
  | ICC World Chambers Federation | member list rendered in JavaScript; no data in the HTML |
  | ICC national committees | same |
  | CACCI (Asia-Pacific) | member *names* in the page, but exactly one member URL in the whole document |
  | World Chambers Network | a search portal over 12,700 chambers, local and national mixed, not enumerable |
  | Wikipedia | 93 pages, mostly bilateral and city chambers, 18 country subcategories |

  So these five rows are hand additions and `Provenienza` stays **empty**:
  CACCI's map named the organisations, every URL was resolved and read
  separately, and calling that a batch would put a directory's name on work it
  did not do — which is the one thing the column must not be used for.

  Coverage moves from 102 of the 193 UN member states to 107. That is the
  honest yield of a subsection with no register behind it, and it says the
  remaining 86 will come one at a time rather than in an import.

  Two candidates were dropped for the usual reason: Timor-Leste's chamber sits
  behind a Cloudflare challenge and Papua New Guinea's domain does not resolve.
  Sweden was looked for and not added — `chamber.se` is gone, and
  `svenskhandel.se` is a trade federation, not the chamber.

  **`validate.py` caught a mistake of mine here, not a pre-existing one.**
  CACCI also names Mongolia's chamber, and I probed and verified it without
  first checking it against my own list of missing countries — where Mongolia
  is not, because `mongolchamber.mn` has been in the catalogue all along. The
  canonical-URL check added two entries ago failed the run and named both
  lines. It is the second duplicate it has caught in two batches; the first
  was a real data error, this one was carelessness, and the check does not
  care which.

- **Eleven official gazettes, and a row that was hiding a continent.** Coverage
  in `Gazzette Ufficiali & Legislazione` goes from **70 of the 193 UN member
  states to 102** — and 22 of those 32 came from widening one existing row.

  **Gazettes.Africa was filed under `Africa`.** Its own navigation names the
  24 countries whose gazettes it holds, so `Paese / Area` now lists them.
  The `Note` says plainly what the row is: an archive of where the issues can
  be read, **not the official publisher**. That distinction matters for how the
  coverage figure should be read, and it is the reason the note spells it out
  rather than letting a country code imply more than it should.

  The eleven added by hand are official publishers: Albania's QBZ, Armenia's
  ARLIS, Bahrain's Legislation Commission, Bosnia's Službeni glasnik, Georgia's
  Matsne, Iceland's Stjórnartíðindi, Moldova's Monitorul Oficial, Montenegro's
  Službeni list, Morocco's SGG, North Macedonia's Службен весник, and
  Uzbekistan's LEX.UZ.

  **This is the second bacino in a row with no register behind it**, and that
  is now a pattern rather than an accident. The plan credited all of bacino A
  with "completezza misurabile"; on the evidence, that holds for two of the
  four registers tested and fails for two:

  | Register | Directory | Held up? |
  |---|---|---|
  | Statistics offices | UN Statistics Division | yes |
  | Central banks | BIS, plus Wikipedia for the rest | yes |
  | Chambers of commerce | — | no: nothing enumerable is reachable |
  | Official gazettes | — | no: same |

  For gazettes the attempts were the Law Library of Congress *Guide to Law
  Online: Nations* (a LibGuides page whose country list is JavaScript), WIPO
  Lex and ILO NATLEX (both 404 on their directory paths), and a Wikipedia list
  that does not exist. What is reachable is regional: Gazettes.Africa for 24
  African countries, and nothing comparable elsewhere.

  So the eleven were found one at a time and `Provenienza` stays **empty** on
  all of them, as it did for the chambers. Four candidates were rejected for
  the usual reason and one for a subtler one: Tunisia's IORT serves 159 bytes,
  Vietnam's `congbao.chinhphu.vn` does not resolve, Algeria's `joradp.dz` is a
  998-byte frame stub, Kazakhstan's `adilet.zan.kz` serves a page whose visible
  text is the developer's own notes about meta tags — and **Jordan's entry was
  dropped because `pm.gov.jo` is the Prime Ministry, not the gazette.** A
  government site that answers `200` is still not the source it was meant to
  be.

- **24 data protection authorities**, taking `Autorità Data Protection &
  Privacy` from **42 of the 193 UN member states to 62** — plus Guernsey,
  Hong Kong, the Isle of Man and Jersey, which have authorities but are not
  member states and so do not move that count.

  This bacino behaves differently from the four before it, and the difference
  is worth naming because the growth plan has only one category for all of
  them. The **Global Privacy Assembly** publishes a list of 101 accredited
  members: it says authoritatively *which* authorities exist and what each is
  called, and links to none of them — every link on that page goes to an
  accreditation resolution in PDF. So the register exists and completeness is
  measurable, but the URLs are not in it. Three shapes now, not two:

  | Register | The list | The links |
  |---|---|---|
  | Statistics offices, central banks | yes | yes |
  | **Data protection authorities** | **yes** | **no** |
  | Chambers of commerce, gazettes | no | — |

  The regional networks do not close that gap: NADPA does not resolve, the
  Ibero-American RIPD returns 404 on its authorities page, and APPA's member
  list is a megabyte of JavaScript with no link in the HTML. The **EDPB** is
  the one exception — it publishes real URLs — and it was worth almost
  nothing here, because 25 of its 27 authorities were already catalogued.
  Only Liechtenstein was new. Europe was already done.

  So the 24 URLs were resolved and read one at a time, and `Provenienza` stays
  empty. **Armenia is why that matters**: the obvious candidate, `foi.am`,
  answers `200` and is the Freedom of Information Center of Armenia — an NGO,
  not the Personal Data Protection Agency the GPA list names. It is not in.

  Nine more are out for the usual reasons: Cloudflare challenges on Israel's
  and the Philippines' authorities, dead DNS for Gabon, Ghana, Georgia, Qatar
  and Tunisia, and pages too thin to identify anything for Senegal (457 bytes)
  and Uganda (541).

- **Two authorities were already catalogued, filed by their other mandate.**
  Chile's **Consejo para la Transparencia** sits under `AML, Sanzioni & PEP`
  and Colombia's **SIC** under `Antitrust & Concorrenza`. Neither filing is
  wrong — both bodies are genuinely multi-mandate — but neither is where a
  privacy lookup would find them, and the rows are left where they are because
  moving one is a different decision from adding one.

  Both slipped past the check I ran for exactly this: I searched existing rows
  for privacy words in the name, URL and note, and neither *Consejo para la
  Transparencia* nor *Superintendencia de Industria y Comercio* contains one.
  What caught them was the canonical-URL check, failing the run on the
  duplicate hosts — its third find in three batches. **Searching by name looks
  for sources you already know how to describe; searching by host does not.**

  Italy's Garante is the same shape, under `Italia`, and likewise untouched.

- **23 financial supervisors**, taking `Autorità di Vigilanza Finanziaria &
  Regolatori` from **42 of the 193 UN member states to 65**.

  **IOSCO is the second register of the "list without links" kind**, which
  settles that the data protection case was not a one-off. Its membership page
  names 134 members — as `Jurisdiction - Organization` inside a dropdown — and
  links to none of them; the per-member detail page is JavaScript. The IAIS
  page is the same: 225 external links, every one of them to `iais.org` or its
  own portal. So the expected set is knowable and the URLs are not, and the 23
  below were resolved and read one at a time with `Provenienza` left empty.

  Of IOSCO's 134 entries, 102 map to a country; 43 of those were already
  catalogued, leaving 59 candidates. Bot walls took nine of them — Albania,
  the Dominican Republic, Mauritius, Pakistan, the Philippines, Slovenia and
  Thailand all answer a challenge rather than a page — and Angola, Indonesia
  and Vietnam could not be reached at all. Romania's `asfromania.ro` returns a
  page whose only text asks whether you are a human.

  **Two candidates were dropped because the catalogue already had them under
  another hat.** IOSCO lists the Bermuda Monetary Authority and the Cayman
  Islands Monetary Authority as its members for those jurisdictions, and both
  are in `Banche Centrali & Autorità Monetarie` — the same institution
  supervises and issues currency. The host check caught them before they were
  written, rather than `validate.py` catching them after.

  That is the change this batch actually reflects: after the privacy
  authorities, where two rows were missed because I searched existing names
  for words like "privacy", the check now runs on **hosts** before anything is
  built. A dozen of IOSCO's members are central banks — Armenia, Bahrain,
  Czechia, Georgia, Hungary, Ireland, Iceland, Lithuania, Malawi, Russia,
  Slovakia, Uruguay — so the same collision was going to happen again, and by
  a wider margin.

- **Nine cadastres and land registries**, taking `Catasti & Registri
  Immobiliari` from **23 of the 193 UN member states to 32** — and closing the
  survey of bacino A, which the growth plan had described as seven registers
  with "completezza misurabile".

  Cadastres are the third register with **no enumerable directory at all**,
  alongside chambers of commerce and official gazettes. EuroGeographics — the
  network of national mapping and cadastral agencies, and already a row in this
  subsection — serves a 1.1 MB members page with four external links, none of
  them a member. ELRA's members page has two. IPRA-CINDER returns nothing at
  all, FIG's member list is a 1,352-byte stub, and UNECE's land administration
  page answers `403`.

  So the survey now reads, complete:

  | Register | Covered | Directory |
  |---|---:|---|
  | Statistics offices | 180/193 | list and links |
  | Central banks | 173/193 | list and links |
  | Chambers of commerce | 107/193 | none |
  | Official gazettes | 102/193 | none |
  | Financial supervisors | 65/193 | list, no links |
  | Data protection authorities | 62/193 | list, no links |
  | **Cadastres** | **32/193** | **none** |

  **Two of the seven have what the plan assumed all seven had.** That is the
  finding worth carrying forward: "one entry per country" describes the
  *world*, not the *directories*, and only two bodies publish the world in a
  form a machine can read.

  Two candidates here were rejected for identity, and both were close enough
  to be worth recording. Iceland's `lmi.is` redirects to
  **Náttúrufræðistofnun**, the Institute of Natural History — the land survey
  was folded into it, and the page that answers is not a land registry.
  Denmark's cadastre moved to the **Klimadatastyrelsen**, whose site carries
  no occurrence of *matrikel* at all; a climate data agency answering `200` is
  not evidence that the cadastre is there. Six more were out for bot walls
  (Lithuania, Greece, Israel, Mexico), dead DNS (Croatia, South Africa,
  Rwanda) or a guessed path that 404s (Italy, Japan).

### Changed

- `scripts/validate.py` now rejects a repeated `Fonte` when nothing
  distinguishes the rows. Two sources may legitimately share a name —
  **National Bureau of Statistics** is Nigeria, Tanzania and Antigua, and
  **The Sun** is a British tabloid and a Nigerian daily — so a repeat is only
  an error when the rows carry the same `Paese / Area`, or when either is
  missing one.

  The rule was chosen by measuring it, not by intuition. The catalogue had 22
  repeated names; the check flags 5 and lets 17 through, and every one of the
  five turned out to be a real duplicate while all seventeen are namesakes in
  different countries. A bare name-collision check would have reported all 22
  and been ignored.

- **`scripts/validate.py` compares URLs by what they identify, not by how they
  are spelled**, and warns when one row's URL sits inside another's.

  The old check compared URLs verbatim apart from case and a trailing slash, so
  `http://x.org/news`, `https://www.x.org/news` and `https://x.org:443/news` —
  one page written three ways — read as three distinct rows. Scheme, `www.`, a
  default port and the trailing slash now all come off before comparing; the
  query string stays, because `?id=1` and `?id=2` are different pages. This
  finds nothing in the catalogue today, which is the answer to a question that
  had never actually been asked: an earlier entry here asserted an
  exact-domain check that `Fonti_OSINT.csv` did not have.

  The second rule is the one the growth plan asked for, and it could not be
  what that plan implied. 106 hosts appear on more than one row — `github.com`
  on 18, `gov.br` on 11 — so flagging a repeated host would have reported 106
  pairs of nothing and been ignored, exactly as a bare name-collision check
  would have been. What is worth a look is narrower: two rows on one host where
  **one URL is a path inside the other**. Measured, that finds 11 pairs, and
  about a third are one source entered twice under two names — `rnz.co.nz`
  twice for its Pacific desk, `europa.eu` twice for Eurobarometer — while the
  rest are genuinely separate desks of one outlet, like `bbc.com/news` and
  `bbc.com/news/world`.

  A third is too low to fail a build on and much too high to throw away, so
  `validate.py` grew **warnings**: printed, counted, and left to a person, with
  the exit code untouched. It is the first check here that does not claim more
  certainty than it has.
- **`Fonti_OSINT.csv` gains a tenth column, `Provenienza`.** It records which
  directory a row came from and in which batch, as `<list>:<YYYY-MM>`.
  `scripts/discover_candidates.py` stamps it automatically; rows added by hand
  leave it empty.

  **This changes the column structure, so the next release is a major version
  bump** — the first one this catalogue has had.

  The field exists because the catalogue cannot grow much further without it.
  Every bulk addition so far was small enough to review row by row: the IFCN
  pilot was 79 rows and was read one at a time. At a few thousand rows that
  stops being possible, and the alternative — accepting a batch on a sample —
  only works if a rejected batch can be identified and removed in one
  operation. Without provenance it cannot, so a bad directory would have to be
  unpicked by hand, which is the same problem in a worse form.

  It also makes quality measurable rather than asserted. Once the monthly link
  check has a few months of history, the dead-link rate *per batch* says which
  directories are worth using — a fact, where today there would only be an
  impression.

  138 rows are backfilled from git history rather than from guesswork:
  `ifcn:2026-08` (79), `ifcn:2026-09` (7) and `opensanctions:2026-08` (52),
  identified by the commits that introduced them. The remaining 4,986 stay
  **empty**, which here means "not determined", as it does in every other
  optional field: those rows were curated by hand over time and their origin is
  genuinely unknown. Filling them with a plausible-looking label would defeat
  the purpose of the column.

  `scripts/validate.py` rejects a malformed stamp — a bare list name with no
  batch, an impossible month, an uppercase list — while accepting an empty
  field. `scripts/test_validate.py` is new and covers those rules along with
  the requirement that `validate.py` and `discover_candidates.py` agree on the
  column list, since a drift between them would silently emit rows of the
  wrong shape.
- `README.md`'s source counts brought back in line: the catalogue now
  reads 5,124 sources, not 5,108, with six of the twelve category rows
  adjusted for the sixteen restorations and ten additions since `v0.5.1`.
  Field-coverage percentages were re-derived and are unchanged.

  Every figure was recomputed from the CSV rather than adjusted by hand,
  and the twelve category rows now sum exactly to the declared total —
  a check the table had never been held to before.

- `CONTRIBUTING.md`'s bulk-import section says two things it left implicit.
  A `Provenienza` stamp is legitimate whenever the rows came from one directory
  in one pass — `scripts/discover_candidates.py` stamps the directories it
  knows about, but it is not the only way a batch can arrive, and the previous
  wording read as though it were.

  And **a directory is a source of candidates, not of facts.** That is the
  lesson of `unsd:2026-09` above, and it is now stated where someone about to
  import will read it: the rows have to be fetched and read for the name the
  page gives itself *before* the batch is stamped. The sample check comes
  after, and cannot stand in for it — a sample drawn from rows nobody
  identified only measures how consistently they were not identified.

### Fixed

- **`CITATION.cff` said the catalogue held 5,098 sources when `v0.5.1` shipped
  5,108.** That release bumped `version` and `date-released` and left the count
  behind, so the citation metadata described a snapshot that never existed.
  The count is corrected to the figure `v0.5.1` actually had; all three fields
  move together at the next release.

  The number was right at every release up to `v0.5.0` and then drifted,
  because updating it is a hand step nobody wrote down. `CONTRIBUTING.md` now
  has a **Cutting a release** section listing the four files that carry numbers
  and the order to touch them, which is the part that stops it happening again
  — a lone correction would just be the same step missed next time.

- Five duplicate rows resolved, all the same fault: a bulk import had added an
  organisation's **corporate site under the name of its fact-checking arm**,
  while the actual fact-check page was already in the catalogue. Four of the
  five came from the IFCN pilot — this is not something hand curation does to
  itself, and it is the failure mode the new check exists to catch.

  Removed as duplicates, each because the real page is already listed:
  **AP Fact Check** at `ap.org`, which is AP's corporate site, while
  `Associated Press` is catalogued at `apnews.com` and the genuine hub at
  `apnews.com/hub/ap-fact-check`; **EFE Verifica** at
  `efe.com/efe/espana/efeverifica/50001435`, a deep link with a numeric id to
  the same thing as `verifica.efe.com`; and **Reuters Fact Check** at
  `reutersagency.com`, whose own title reads "Reuters: The Trusted,
  International News Agency", with both `Reuters` and the real
  `reuters.com/fact-check` already present.

  Renamed, each taking the name the site gives itself rather than one invented
  here: **Tempo** at `en.tempo.co` becomes **Tempo English** (its title is
  "Tempo.co English"), and **The Canadian Press** at `thecanadianpressnews.ca`
  becomes **The Canadian Press News** (its title is "The Canadian Press News
  Home"), leaving the agency's own `thecanadianpress.com` to keep the plain
  name.
- Thirteen more sources removed in `v0.5.0` restored to `Fonti_OSINT.csv`:
  **Visão**, **World Chambers Federation (ICC)**, **Dillinger News**,
  **Department of Statistics** (Jordan), **INMETRO Brazil**, **National
  Institute of Statistics (INS)** (Romania), **Media Observatory**,
  **Office national de la statistique** (Mauritania), **Poligrafi**,
  **Statistical Office of Slovenia (SURS)**, **W3C**, **Camera di
  Commercio — Tunisia** and **Camera di Commercio — Angola**. With the
  three restored earlier, that accounts for sixteen of the twenty-one.

  Every one of these was removed on a connection-level error and nothing
  else. No server ever said the resource was gone. Under the rule now in
  `CONTRIBUTING.md` none of them was ever a candidate for removal, so
  this undoes a deletion that had no evidence behind it rather than
  asserting a new claim.

  The domains do exist. Each was resolved through two independent public
  resolvers over DNS-over-HTTPS — Google and Cloudflare — and all
  thirteen return `NOERROR` with real A records. The method was
  controlled first: an invented domain returns `NXDOMAIN` from both, live
  sites return `NOERROR`, and — the case that matters — domains this
  environment cannot reach over HTTP still resolve normally, so the
  network filtering in front of HTTP is not reaching into DNS answers.

  What DNS cannot establish is whether a host serves anything, and no
  network available here can fetch eleven of the thirteen. That gap
  closes on its own: back in the catalogue, they are checked every month
  by `scripts/check_links.py` from a runner on an unfiltered network, and
  a genuinely dead one now surfaces as `gone` with the server's own
  verdict attached. **Camera di Commercio — Angola** and **Camera di
  Commercio — Tunisia** are worth watching there: both answer `200` with
  an empty body from two separate networks, which is inconclusive by the
  same rule that a `200` with no content proves nothing.
- **Sci-Hub** (`sci-hub.se`) stays out, now on evidence rather than by
  default: both resolvers return `NXDOMAIN` for it, across `A`, `NS` and
  `SOA`. The domain has no DNS records at all — consistent with the
  seizures and rotations that domain has been through.

## [0.5.1] — 2026-09-01

### Added

- `scripts/test_check_links.py`, and a step in
  `.github/workflows/validate.yml` that runs it. Until now nothing checked
  the scripts at all: the workflow's path filter listed only `*.csv` and
  `scripts/validate.py`, so a change to `check_links.py` — the code that
  decides which sources get proposed for deletion — ran no checks
  whatsoever. The filter is now `scripts/**.py`.

  The suite is 25 cases, no network, standard library only. Each of the
  three faults that removed a live source in `v0.5.0` has a test named
  after the source it killed, so the failure message says which one is
  about to be lost again. The rest cover what must keep working: a genuine
  parked page, a redirect onto a domain-sale host, `404`/`410` as the only
  status that means gone, and a degraded control probe suppressing every
  removal candidate.

  Writing them immediately caught a real ordering bug: a very short
  placeholder page — `Buy this domain` and little else — was tested for
  emptiness before the parked marker, so it came out `empty` (inconclusive)
  instead of `parked`. That erred toward keeping rows rather than losing
  them, so it hurt nothing, but it did quietly weaken the check.

- Seven IFCN verified signatories missing from the catalogue, growing
  `Fact-Checking & Disinformazione` from 109 to 116 rows: **Cek Fakta —
  Liputan 6**, **Doble Check**, **Factchequeado.com**, **Les
  Surligneurs**, **Local Voices Media Network**, **Kashif**,
  **Provereno.Media**.

  Found by re-running the IFCN signatory list against the catalogue after
  VERA Files showed the discovery pilot's verification could not be
  trusted. `verify_candidate()` calls `check_links.check_url()`, so the
  pilot and the link checker are not two opinions but one, and a source
  the checker misjudged was rejected twice over. Of 146 verified
  signatories with a website, 11 were absent; these seven were fetched
  and answer `200` with their own content, from 144 KB (Kashif) to the
  cap.

  The other four were left out, not rejected: **Belarusian Investigative
  Center**, **INTERNEWS KOSOVA**, **Tech4Peace** answer `403` and
  **Knack Magazine** `405` — anti-bot refusals, which say nothing about
  whether the site is real. Adding them on that basis would repeat the
  error in the opposite direction.

  `Lingua` and `Paese / Area` are still filled only from a signal on the
  candidate's own page, and left empty otherwise. **Doble Check** keeps
  its own `doblecheck.cr`, which redirects to the university radio that
  hosts it, rather than the redirect target.
- Six sources found while cross-checking the maintainer's own browser
  bookmarks against the catalogue, each verified live by
  `scripts/check_links.py` before being added: **Agência Pública** (Brazilian
  investigative nonprofit), **Il Dubbio** (Italian daily), **EU Scream** (EU
  affairs newsletter/podcast), **Webz.io** (open/deep/dark web intelligence
  feed) and **Tax Justice Network — Data Portal**. The sixth, **Ojo
  Público**, is a re-addition: the bookmark pointed at `ojo-publico.com`,
  not the `ojopublico.com` removed as dead in `v0.5.0` — a different
  domain, confirmed to be the same outlet's current one by the page's own
  title and description ("OjoPúblico | Periodismo de investigación").
  `Tax Justice Network — Data Portal` (`data.taxjustice.net`) is a distinct
  URL from the organization's main site already in the catalogue
  (`taxjustice.net`, under `Settori Specifici`); both are kept pending a
  decision on whether the data portal is redundant with the parent entry.

  Seven other bookmarked sources could not be checked at all — this
  environment's outbound proxy returned a 502 on the connection itself for
  `thedial.media`, `rise.ro`, `westafricaleaks.org`, `lalista.news`,
  `direktoro.media`, `ocindex.africa` and `centreforinformationresilience.org`,
  consistently on retry, which is a sandbox-side failure rather than a
  verdict on the sites — they're left out rather than guessed at either way.
  An eighth, `osintcat.net`, returned HTTP 503 on all three attempts and
  landed in the same "blocked, not proof of death" bucket link-checking
  already uses. A ninth, `sassate.it`, resolves fine but doesn't
  self-declare as satire or fit any existing category on inspection, so it
  was left out rather than forced into `disinfo_sources_master.csv` or
  `Fonti_OSINT.csv` without the evidence either would need.

### Changed

- `scripts/check_links.py` can no longer propose removing a source over a
  network failure. A finding is a removal candidate only if the server
  answers `404`/`410`, or the domain serves a placeholder; a refused or
  reset connection, a DNS failure, a timeout, an anti-bot wall and a `200`
  with an empty body are each reported in their own category and marked as
  saying nothing about whether the source exists. The old `dead` bucket,
  which lumped connection errors in with genuine disappearance, is now
  `unreachable` and carries no such implication.

  Three specific faults are fixed, one per source wrongly removed in
  `v0.5.0`. An empty `200` body is classified `empty` rather than `parked`.
  The parked-domain check now takes the strong signal on its own — the
  request landing on a domain-sale host — while a text marker only counts
  on a page small enough to be a placeholder, so a phrase quoted inside a
  real article no longer condemns it; the marker that matched VERA Files,
  `future home of something quite cool`, is a stock web-server placeholder
  rather than a for-sale page and has been dropped entirely.

  Each run now begins with a control probe against reference sites. If it
  cannot reach them, the run cannot distinguish a dead source from its own
  broken connectivity, and the report says so at the top and offers no
  removal candidates at all. That alone would have stopped `v0.5.0`.

  `scripts/discover_candidates.py` is unchanged in behaviour but now
  documents that its `verify_candidate()` calls the same `check_url()`, so
  a rejection there is not independent corroboration of a rejection here.
  `CONTRIBUTING.md`'s removal rule is rewritten to match: it required a URL
  "checked more than once, ideally with different timing", which two runs
  from the same network satisfy while proving nothing. It now requires a
  site-level verdict, confirmation from a genuinely different vantage
  point, and a passing control probe.
- `README.md` and `CONTRIBUTING.md` brought back in line with the data and
  the tooling. The counts had drifted: the catalogue reads 5,108 sources,
  not 5,098, with `Fact-Checking & Disinformazione` at 116 rather than
  109, `Media & Testate Giornalistiche` at 2,100 and `Statistiche & Dati
  Macroeconomici` at 368. Field-coverage percentages were re-derived and
  turned out unchanged.

  The link-checking section described two rules where there are now three,
  and omitted the one that matters most — that only a verdict from the
  site itself can make a row a candidate for removal, and that a run whose
  control probe fails offers no candidates at all. Both are documented,
  with what `v0.5.0` cost when they were missing.

  Two of the four scripts were undocumented. `scripts/discover_candidates.py`
  now has a section of its own, including the caveat that it shares
  `check_url()` with the link checker and so cannot corroborate it, and
  the test suite is documented in both files with the command CI runs.

### Fixed

- Three sources removed in `v0.5.0` restored to `Fonti_OSINT.csv`: **VERA
  Files**, **Central Bank of The Gambia** and **Lanka Business Online**.
  They were never dead. Each was re-fetched and answers `200` with its own
  content — VERA Files 120 KB under the title "Truth is our business.",
  the Gambian central bank 67 KB, Lanka Business Online 120 KB after a
  redirect to `www.`, whose canonical form the row now carries.

  The `v0.5.0` entry called these removals "confirmed dead or parked by
  two independent runs of `scripts/check_links.py` on different days."
  That confirmation was not independent: both runs used the same fetch
  logic, so both reproduced the same three faults rather than checking
  each other. `Connection reset by peer` was read as a dead site when it
  is a verdict on the network path (**Central Bank of The Gambia**); a
  `200` with an empty body was read the same way, when the site merely
  redirects and the checker did not follow (**Lanka Business Online**);
  and the parked-domain heuristic matched `future home of something quite
  cool`, a stock web-server placeholder, on a live site (**VERA Files**).

  The third fault also explains a claim made twice: `v0.5.0` cited VERA
  Files as "independently confirmed dead" because the IFCN discovery
  pilot had rejected it too. It shares the fetch logic, so it failed the
  same way. VERA Files is an IFCN verified signatory — the kind of source
  this catalogue exists to hold.

  Fourteen of the other eighteen removals are still unresolved: they
  cannot be reached from the environment this restore was checked in, and
  that is not evidence either way. Only the four confirmed parked —
  **Ojo Público** (`ojopublico.com`, since re-added on its current
  domain), **Luxembourg Times**, **ReportUSA Albania**, **SupChina** —
  stay out on evidence. The fixes to `scripts/check_links.py` are not in
  this change.
- **AIDAA**'s `domain` in `disinfo_sources_master.csv` set to `N/A`, with
  the name moved into `notes` — the same treatment the six rows in
  `v0.5.0` got, and for the same reason: it names an association that
  recurs as a hoax source, not a site. It was the last row in either file
  with a person or organization name in that column.

## [0.5.0] — 2026-08-10

### Added

- 52 sanctions/AML/PEP authorities, growing `Sanzioni, PEP & Compliance`'s
  `AML, Sanzioni & PEP` subsection from 52 to 104 rows. Second pilot of
  `scripts/discover_candidates.py` (`--source opensanctions`), sourced
  from OpenSanctions' own catalogue of the official publishers it
  aggregates. That catalogue turned out to be far noisier than IFCN's:
  a first pass tagged on `list.pep` pulled in national parliaments,
  cited because their members are PEPs by holding office — 115 of 169
  such datasets' publishers were legislatures, against at most one for
  every other tag. Dropping `list.pep` (keeping the cleaner
  `list.pep.bulk`) fixed that structurally; a keyword filter catches
  the rest, but not every language (an English-only list won't stop
  a Riigikogu or a 全国人民代表大会), so this source's output was reviewed
  by hand rather than added on verification alone. Two more were
  dropped by hand from the reviewed set: `Office of Foreign Assets
  Control` pointing at the generic `treasury.gov` (redundant with the
  two OFAC rows already in the catalogue, which point at OFAC's actual
  tools) and `United States Navy` (not a plausible sanctions/PEP/AML
  source).
- 79 fact-checking organizations, growing `Fact-Checking & Disinformazione`
  from 30 to 109 rows. Discovered via `scripts/discover_candidates.py`, a
  pilot for growing the catalogue without lowering the bar for what goes
  into it: candidates come from the IFCN's own "Verified Signatory" list
  (an already-curated directory, not open scraping), each one is fetched
  for real and only kept if it resolves to actual content — of 84
  candidates not already in the catalogue, 5 were rejected as dead or
  parked, including `verafiles.org`, independently confirmed dead in the
  removal below. Language and country are filled only from a signal on
  the candidate's own page (an `<html lang>` attribute, a non-generic
  ccTLD); everything else is left empty rather than guessed. One entry,
  IFCN's plain **"Reuters"** pointing at `reutersagency.com` (their
  corporate site, not a fact-check page), was renamed **Reuters Fact
  Check** to avoid reading as a duplicate of the existing wire-service
  **Reuters** row.
- RSS feeds for **Euronews**, **Africanews**, **DW News**, **DW English** and
  **Hacker News**, which had none. Each was found by probing the domain already
  in the catalogue and confirming the response was a live feed — item count and
  most recent post date — rather than trusting the URL's shape.
- `scripts/check_links.py` and a scheduled workflow
  (`.github/workflows/link-check.yml`) that fetches every URL in both files
  once a month, since `scripts/validate.py` only checks that a URL is
  well-formed, not that it still resolves, and nothing was watching the
  over 6,000 live URLs between pushes. A failed request is retried up to three
  times with a delay and a different browser identity before being reported,
  so an anti-bot block doesn't get reported as a dead link; and a 200
  response is only accepted if the body doesn't look like a parked or
  for-sale page — the same failure mode that got past a plain status check
  in `v0.2.0` (see below). Findings land as a comment on one recurring
  issue rather than a new issue every run. The workflow only reports; it
  never edits either CSV.

### Fixed

- **RTS — Radio-televizija Srbije**'s `RSS Feed` cleared. It pointed at
  `https://rss.html` — not a real domain, but RTS's own homepage markup
  (a protocol-relative `rel=alternate` href with no host) copied verbatim.
  The real target, `https://www.rts.rs/rss.html`, exists but returns a
  completely empty RSS channel, and no working feed was found elsewhere
  on the site.
- Six rows in `disinfo_sources_master.csv` — **Associazione Agitalia**,
  **Avvocato Giacinto Canzona**, **Ermes Maiolica**, **Lorenzo Croce**,
  **Proto Group**, **Senatore Cirenga** — had a person or
  organization name in `domain` instead of a domain. Reading their
  `notes`, none are clone/typo-squat sites; they document recurring hoax
  subjects and personas from BUTAC/Bufalopedia (e.g. "Senatore Cirenga"
  is the fictional senator from the "emendamento Cirenga" hoax), which
  is worth keeping but isn't what `domain` means. `domain` is now `N/A`,
  matching the convention `authentic_domain` already uses for "no
  specific target," and the name moved into `notes`.
  `scripts/validate.py`'s duplicate-domain check now exempts `N/A`, the
  same way an empty field already is — six rows sharing that literal
  value was never a real collision.

### Removed

- 21 sources from `Fonti_OSINT.csv`, confirmed dead or parked by two
  independent runs of `scripts/check_links.py` on different days —
  `scripts/validate.py` had no way to catch these, since a parked-domain
  page or an empty government portal still returns HTTP 200:
  **Sci-Hub**, **Visão**, **World Chambers Federation (ICC)**,
  **Central Bank of The Gambia**, **Dillinger News**, **Department of
  Statistics** (Jordan), **INMETRO Brazil**, **National Institute of
  Statistics (INS)** (Romania), **Media Observatory**, **Office
  national de la statistique** (Mauritania), **Poligrafi**,
  **Statistical Office of Slovenia (SURS)**, **W3C**, **Camera di
  Commercio — Tunisia**, **Camera di Commercio — Angola**, **Lanka
  Business Online**, **Luxembourg Times**, **Ojo Público**, **SupChina**,
  **VERA Files**, **ReportUSA Albania**.

## [0.4.0] — 2026-08-01

### Changed

- Twenty-five outlets now state how they are owned or funded in their `Note`.
  The catalogue already used this convention for 134 rows (`agenzia di stato`,
  `pubblica`, `USA governo`); these were the significant omissions — RT, Press
  TV, CGTN, Xinhua, Al Jazeera, RFI and RFE/RL all carried only a country name.

  Ownership was verified per outlet rather than assumed from the country, which
  mattered: **i24NEWS** is privately held by Altice (Patrick Drahi), **Kompas**
  by Kompas Gramedia, **Saudi Gazette** by the Okaz Organization and **Gulf
  News** by Al Nisr Publishing — labelling any of them state media would have
  been false. Conversely **Arab News** is not simply private: its publisher
  SRMG is controlled through funds tracing to the Saudi sovereign wealth fund.

  The notes keep three distinctions the catalogue already made, because
  collapsing them would misinform: an organ of the state (Xinhua), a public
  broadcaster with statutory independence (RFI, RFE/RL), and a private outlet
  aligned with power. Where ownership rests on investigative reporting rather
  than public record — Egypt Today and Youm7, traced to intelligence-linked
  vehicles — the note attributes the claim to Reporters Without Borders' Media
  Ownership Monitor instead of asserting it.

### Added

- Three chamber federations: **AACCLA** (the AmChams' own federation for Latin
  America and the Caribbean), **FGCCC** (Federation of GCC Chambers) and
  **EBO Worldwide Network**.

### Fixed

- The row named **GCC Chambers** pointed at `gcc-sg.org`, which is the
  Secretariat General of the Gulf Cooperation Council — an intergovernmental
  body, not a chamber federation. Renamed to `GCC — Segretariato Generale`
  and its note corrected. The actual federation, `fgccc.org`, is now listed
  separately.

## [0.3.0] — 2026-07-31

### Changed

- **Renamed `Fonti_OSINT_v.0.1.csv` to `Fonti_OSINT.csv`.** The old name carried
  a version that never moved, so a `v0.2.0` checkout still shipped a file called
  `…v.0.1.csv`. The git tag identifies a snapshot; the filename no longer
  pretends to. Filenames are now stable across releases.

  **This breaks direct links to the old path.** Anything fetching the raw file
  needs the new name, or can pin the `v0.2.0` tag to keep the old one.

## [0.2.0] — 2026-07-31

Column structure is unchanged, so anything reading the previous release keeps
working. What changed is the content, plus tooling to keep it honest.

### Added

- **gNews — Ministero della Giustizia** (`gnewsonline.it`), the Italian Ministry
  of Justice's daily, with its RSS feed. Verified as the ministry's own outlet:
  `giustizia.it` embeds its content and links to it directly.
- Four AACCLA member chambers: **AmCham Honduras**, **AmCham Jamaica**,
  **AmCham Peru** and **VenAmCham** (Venezuela). Distinct from the national
  chambers already listed for Peru and Venezuela.

- `scripts/validate.py` and a GitHub Actions workflow that runs it on every
  push and pull request touching the data. Checks header and field count,
  required fields, URL format, duplicate URLs and domains, ISO 639 language
  tokens, ISO 3166 country codes and regions, and the controlled vocabularies
  for `Accesso`, `evidence_level` and `cats_flag`.
- Documentation of the column conventions in `README.md`: the three accepted
  forms for `Paese / Area` (country code, subdivision, region label), multiple
  values joined with `/`, and the controlled vocabularies.
- Per-field coverage figures in `README.md`, so an empty cell reads as
  "not determined" rather than "none".
- `CITATION.cff`, so the attribution required by CC BY can be generated from
  the repository page.
- Issue forms for proposing a source, proposing a disinformation domain, and
  reporting a data problem, plus a pull request template. The dropdowns offer
  exactly the vocabularies the validator accepts. The disinformation form
  requires a documenting source and evidence level, since naming a domain as
  disinformation is not a claim this list takes on suspicion alone.
- Badges for CI status, release, stars and issues.

### Changed

- Moved 28 Middle Eastern outlets from the `Africa` subsection to
  `Medio Oriente & Nord Africa (MENA)` — Lebanese, Jordanian, Syrian, Iranian,
  Iraqi, Gulf, Israeli and Palestinian titles that had no African remit.
  Publications that *cover* Africa from elsewhere (Jeune Afrique, Le Monde
  Afrique, TRT Africa, Al Jazeera Africa and others) stay under `Africa`:
  the subsection tracks editorial focus, not where a title is published.

### Fixed

- **AmCham Mexico** pointed at `amcham.com`, a parked domain advertising itself
  as for sale, rather than the chamber. Corrected to `amcham.org.mx`. The row
  looked healthy — the URL was well-formed and returned HTTP 200 — which is why
  automated link checking alone doesn't catch this class of error.
- Nine `Paese / Area` values that matched none of the dataset's conventions:
  `SV_C`, `GA_C`, `SL_C` (stray `_C` suffix), `FR/LU/LU` (spurious country and
  a duplicate), `Globale/Asia`, and two rows using the bare label `Sud`.
- `IT-Calabria/Sicilia` and `IT-Puglia/Basilicata` now fully qualify both
  tokens (`IT-Calabria/IT-Sicilia`, `IT-Puglia/IT-Basilicata`), so splitting a
  multi-value field on `/` always yields independently valid values.

## [0.1.0] — 2026-07-24

Initial release.

### Added

- `Fonti_OSINT_v.0.1.csv` — 4,974 sources across 12 macro-categories, with
  columns for category, name, URL, RSS feed, language, geographic scope,
  access type and notes.
- `disinfo_sources_master.csv` — 114 documented disinformation domains,
  covering the Doppelganger impersonation clones and Italian fake-news and
  satire networks, with attribution, documenting source and evidence level.
- `README.md`, `CONTRIBUTING.md`, `LICENSE` (CC BY 4.0) and `.gitignore`.

[Unreleased]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.5.1...v1.0.0
[0.5.1]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.5.0.0...v0.5.1
[0.5.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.4.0...v0.5.0.0
[0.4.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Leapfrog-LSA/osint-sources-disinfo-watchlist/releases/tag/v0.1.0
