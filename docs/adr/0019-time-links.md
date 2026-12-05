# ADR-0019: Time links: dated items in one table, window links found on read

- **Status:** Proposed
- **Date:** 2026-12-05
- **Related:** E15 (US-15.1..15.5), US-05.1, US-05.2, US-07.1, US-07.3, US-07.6, US-13.2, INV-LK-01, INV-LK-02, INV-LK-05, INV-LK-06, INV-ID-01, NFR-PERF-02, NFR-PERF-34, NFR-QA-10, domain §9.1, §9.2, ADR-0004, ADR-0005, ADR-0010

## Context

- Today a connection is a **subject** (an identifier key or an entity) with counted mentions in 2 or more documents (INV-LK-01, domain §9.1). Two sources connect only when they share the same value.
- E15 adds links by **time**: a news article and a price move connect when they fall within a window the user chooses, for example ±3 days (US-15.3). That is a link between two items, not one shared value.
- The window is chosen on screen (US-15.3 AC1). A stored link for every possible window is not possible.
- Dated items come from four places: source dates (US-15.1 AC2), dates mentioned in text (US-15.1 AC1), moves in a numeric series (US-15.2 AC2), and extracted events (US-15.5, needs US-13.2).
- A daily series over 10 years has about 3,650 points. Linking every point to every nearby document would bury the screen (US-15.3 AC4, INV-LK-06).
- Derived rows must stay consistent with decisions in the same commit (ADR-0005). Connections are never edited by hand (INV-LK-05).
- Every link must show its evidence with a locator (INV-LK-02, NFR-QA-10). A time link has two items, each with its own locator.
- The connections screen opens in ≤ 2 s on TD-2 (NFR-PERF-02) and updates ≤ 2 s after a file finishes (NFR-PERF-34).
- E15 is a post-v0.1 draft. Nothing here changes v0.1.

## Options considered

**1. Dates as identifiers** (key `date:2022-03-16`, reuse the connection rows).
- ➕ No new link kind. The connections screen, ignore, ranking and evidence work as they are.
- ➖ Only the exact same day links. "Two days before the move" never shows.
- ➖ Common dates (every email on a busy day) make large, weak connections (INV-LK-06).
- ➖ Series points have no text, so they are not mentions.

**2. Date buckets as identifiers** (key `week:2022-W11` or `month:2022-03`).
- ➕ Same reuse as option 1. Catches near dates.
- ➖ Items one day apart across a bucket edge never link; items six days apart inside a bucket do.
- ➖ The window is fixed by the bucket, not chosen by the user (US-15.3 AC1).

**3. Store pairwise time links as derived rows for a few fixed windows.**
- ➕ Fast reads. Fits ADR-0005 like other derived rows.
- ➖ Rows grow with the square of the items per window. A busy month of email against daily news is millions of pairs.
- ➖ Only the fixed windows work. Every new window is a rebuild.

**4. One derived `dated_item` table, window links found on read.**
- ➕ Any window the user picks. Storage grows with items, not pairs.
- ➕ Item rows follow ADR-0005: rebuilt per touched document in the same commit.
- ➖ A new query path next to the connection table, with its own paging and performance check.
- ➖ Time links are a second kind of link, with their own rule next to INV-LK-01.

## Decision

Use **option 4**.

**Stored input (machine output, project store, ADR-0004)**
- `date_mention`: document, segment, locator, raw text, normalized ISO 8601 value, precision (`year`, `month`, `day`, `minute`), time zone used. Written by the rule-based step in Stage A, like identifiers (US-15.1 AC1). Not an identifier: it never makes a subject connection (rejects option 1).
- `document.source_date` and its origin (`email_header`, `file_metadata`, `mapped_column`) (US-15.1 AC2).
- `series` and `series_point`: a mapped CSV or JSON file becomes a series with name, unit label and a point per row (date, value, row locator). Points are not text segments and are not indexed for search (US-15.2 AC1).
- Ambiguous day/month order uses the project setting, stored on each mention (US-15.1 AC3). ASSUMPTION: the default comes from the project region, as for phones.

**Derived rows (ADR-0005)**
- `series_move`: a change of at least X% over N days, with start, end, direction and size. Rebuilt for one series when its points or the move settings change. ASSUMPTION: defaults N = 1 day, X = 5%.
- `dated_item`: one row per source date, date mention, series move and (later) event. Holds kind, document, locator, start day and end day (a month-precision date spans the month), and the subjects of its document (identifier keys and entities) for the combined-link check.
- Rebuilt per touched document in the same commit as the Stage A result, re-scan or decision. A document that is Missing or ignored drops out, as for connections (domain §9.1).
- Series points are **not** dated items. Only moves are (US-15.3 AC4).
- Index on `(start_day, end_day)`.

**Time links (read path)**
- A **time link** is two dated items from 2 distinct documents whose date ranges are no more than W days apart, W set on screen (US-15.3 AC1). Proposed new rule: INV-LK-07, to add to the domain when this ADR is accepted.
- It shows both items with their locators and the gap in days, and which came first (US-15.3 AC2). It meets INV-LK-02 with exactly 2 mentions in 2 documents.
- Found by a range query over `dated_item`, paged like the connections list. Never stored.
- Ranking: links that also share a subject first (US-15.3 AC3), then smaller gap, then higher precision, then start day.
- Wording is "close in time". Never "caused", "impact" or "effect" (US-15.3 AC2).
- An item with no usable date is never a dated item. The timeline lists it under "Date unknown" (US-15.4 AC3).
- Ignore works on a dated item, logged as a decision like other ignores (US-07.4).

**Crates**
- Date parsing: a new pure module in `mk-identifiers` (no I/O, layering rules).
- Series and moves: `mk-mapping` (series mapping) and `mk-graph` (move and link rules, pure).
- Storage and queries: `mk-store`; services in `mk-core`; a new `TimeLinkQuery` beside `ConnectionQuery`.
- Timeline: a new UI tab reading `dated_item` and `series_point` by range (US-15.4).

## Consequences

**Easier**
- The user picks any window without a rebuild.
- Storage stays linear in the number of dated items.
- Subject connections keep their meaning. INV-LK-01 does not change.
- Extracted events (US-15.5) plug in as one more `dated_item` kind.

**Harder**
- A second read path to keep fast on large projects. Wide windows over busy periods return many pairs and need paging and a cap.
- A second link kind on the connections screen: filters, empty state (US-07.6) and evidence views need a time variant.
- Date parsing has many formats and locales. Wrong parses make wrong links.
- Schema change (new tables, new derived rows) and a worker protocol bump for date mentions.

**Follow-ups**
- Domain: add INV-LK-07 (time link rule), `date_mention`, `series`, `series_point`, `series_move`, `dated_item` to §5, and dated items to §9.1 when accepted.
- NFR: a time-link query target, for example p95 ≤ 200 ms for the first page with W = 7 on TD-2 plus a 10-year daily series. ASSUMPTION: target and test data to be set with the milestone.
- Test corpus: add a daily series, dated news and rate decisions to the corpus generator, with ground-truth time links.
- Property test: `dated_item` rebuilt from scratch equals incremental updates, as in ADR-0005.
- Quality checks: date parsing precision and recall on the corpus; ambiguous day/month cases.
- Milestone: none yet; E15 is post-v0.1 (requirements §6).
- Open: requirements Q10 (time-only links), Q11 (user event rules), Q12 (time zones).
