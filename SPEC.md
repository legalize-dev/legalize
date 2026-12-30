# Legalize Format Spec v0.5

Minimal contract for all country repos. Each country's legal system is different — this spec defines what MUST be consistent, and what each country decides for itself.

Key words `MUST`, `MUST NOT`, `SHOULD` and `MAY` are used as in RFC 2119.

## Conformance

A conforming repo declares itself in `.legalize.yml` at the repo root:

```yaml
spec_version: "0.5"
country: "fr"
layout:
  - directories: ["*"]
    path: "{directory}/{identifier}.md"
```

| Key            | Description                                                        |
| :------------- | :----------------------------------------------------------------- |
| `spec_version` | The version of this spec the repo conforms to.                      |
| `country`      | ISO 3166-1 alpha-2 code, matching the `country` in every file.      |
| `layout`       | One entry per group of directories that share a shape.              |
| `directories`  | The directories this entry covers, by name, or `["*"]` for the rest. |
| `path`         | How a file's path is built. See [Directory layout](#directory-layout). |

A repo whose directories do not all have the same shape names the ones that differ and
leaves the rest to `*`:

```yaml
spec_version: "0.5"
country: "pt"
layout:
  - directories: ["pt"]
    path: "{directory}/{id_sha1_2}/{identifier}.md"
  - directories: ["*"]
    path: "{directory}/{identifier}.md"
```

Matching has no ordering rules, so an entry cannot be shadowed by where it sits in the
file:

- **A directory named literally wins over `*`**, wherever the two entries appear.
- **At most one entry may use `*`,** and `*` is the entry's whole list — never mixed with
  names.
- **A directory matching no entry is an error.** A consumer MUST fail rather than fall
  back to a shape it guessed.

A repo that lists only `*` says nothing about which directories it has, and that is fine:
every file names its own directory in the frontmatter, so no consumer needs the manifest
to enumerate them.

**A repo with no `.legalize.yml` predates this version.** A consumer meeting one MUST read
it as if it declared exactly this, and MUST NOT assume anything else this document
requires. A repo whose files are not laid out this way therefore does not conform until it
adds a manifest — the fallback cannot detect that it is wrong, it can only return paths
that are:

```yaml
layout:
  - directories: ["*"]
    path: "{directory}/{identifier}.md"
```

**A consumer MUST refuse a repo whose `spec_version` is newer than the version it
implements.** Reading a newer manifest with older rules yields paths that are wrong
rather than absent, and a 404 for a law that exists is the failure this spec is least
able to make visible. This is what lets a later version add a key: an unknown placeholder
already fails loudly, but an unknown key would otherwise be ignored in silence.

The manifest exists so that a consumer can compute the path to any law after fetching
one file. It is repo metadata, not a legislative record: it carries no `Source-Date`
trailer, so history sync ignores it.

## Mandatory (all countries)

### YAML frontmatter

Every law file carries these 8 fields, plus `jurisdiction` where the country partitions
by one:

```yaml
---
title: "Full official title of the law"
identifier: "OFFICIAL-ID-123"
country: "xx"
rank: "law_type"
publication_date: "YYYY-MM-DD"
last_updated: "YYYY-MM-DD"
status: "in_force"
source: "https://official-source-url"
---
```

| Field              | Description                       | Format                                                                     |
| :----------------- | :-------------------------------- | :------------------------------------------------------------------------- |
| `title`            | Full official title               | String                                                                     |
| `identifier`       | Official ID from the source       | String, unique — see [Identifiers](#identifiers)                           |
| `country`          | ISO 3166-1 alpha-2 country code   | `es`, `fr`, `se`, `kr`, `de`, `uk`, ...                                    |
| `rank`             | Type of legal text                | Free-form string, country-specific                                         |
| `publication_date` | Original publication date         | ISO 8601 date                                                              |
| `last_updated`     | Date of the latest reform included | ISO 8601 date                                                              |
| `status`           | Legal status                      | `in_force`, `repealed`, `partially_repealed`, `annulled`, or `expired`     |
| `source`           | URL to the official source        | Valid URL                                                                  |
| `jurisdiction`     | Sub-national jurisdiction, when the country has them | String, and the file's directory — see [Directories](#directories) |

Six of them — `title`, `identifier`, `country`, `rank`, `status` and `source` — are
always present, and so is `jurisdiction` where the country has one. **The two date fields
are required whenever the source states the date, and omitted when it does not.**

`country` follows ISO 3166-1 alpha-2 with two exceptions: `uk` (the ISO code for the
United Kingdom is `gb`) and `eu`, which is reserved by ISO but not assigned to a country.
We are aware of the `uk` mismatch and may change it to `gb` in the future; until then
`uk` is the value in every published file.

Additional fields are welcome. Korea adds law sub-types, the UK adds `type_code` and `document_main_type`, France may add code structure metadata. These are country-specific extensions.

**A date field carries a date the source states.** A placeholder standing in for an
unknown date — `1900-01-01`, the Unix epoch, today — MUST NOT be written into one, and a
consumer MUST treat an absent date field as unknown rather than substituting one of its
own. A norm whose date the source does not give is published without that field.

An omitted date is rare and it is not a defect: three files of a real 171,734-file corpus
carried `last_updated: "1900-01-01"` before this rule, all of them corrections whose
source states no version date. Three wrong dates are harder to find than three absent
ones, which is the whole argument. See [Dates](#dates).

### Identifiers

The `identifier` is both a law's public name and its file name. A second act resolving to
the same string does not merely collide in an index: it replaces the first law's file,
and the first law leaves the corpus with nothing in git to show it was ever there. In a
partitioned repository it need not even replace a file to do damage — two laws under one
name in different directories are two rows fighting for one key in every consumer that
stores them together. One country published 6,862 such pairs before this section
existed, and in about 8 % of them the surviving file held the wrong act under the
right name.

1. **The identifier is the key, and it is unique across the repository.** Not within the
   directory that holds it: a consumer stores laws by identifier, and the ones that do
   this store them for a whole repository at once — the reference implementation's table
   has the identifier as a global primary key over 763,144 rows. A rule that only promises
   uniqueness per directory promises less than every consumer needs, and the gap is
   invisible until two jurisdictions of one country each publish a law under the same
   name and the second overwrites the first in the consumer rather than in the repository.

   Repository-wide is also what publishers already do. Making the rule match costs a
   conforming repo nothing: measured across the three jurisdictions of the largest
   partitioned repo, 171,737 laws, zero identifiers appear twice.

2. **The country's rule supplies the discriminant.** Where a source reuses one number for
   unrelated acts, whatever the source uses to tell them apart MUST be part of the
   identifier — a gazette series, a chamber, an issuing body. The discriminant belongs in
   the identifier and never in the path: the path is derived *from* the identifier, so it
   can never disambiguate it.

3. **A residual collision is an error, and the second act is still published.** When two
   acts collide despite the rule, a publisher MUST NOT overwrite the first. It MUST write
   the second under a derived identifier:

   ```
   {identifier}-{publication_date:YYYYMMDD}      first choice, stable across runs
   {identifier}-{sha1(source_url)[:8]}           when the publication dates match too
   ```

   and it MUST then report the run as failed, after publishing everything publishable. An
   ugly name is visible and fixable; a missing law is neither. The red run is what gets
   the country's identifier rule fixed.

4. **A derived identifier says so.** A file named under (3) SHOULD carry the identifier it
   collided with:

   ```yaml
   ambiguous_identifier: "OFFICIAL-ID-123"
   ```

   That is what makes the set findable — by a maintainer fixing the rule, and by a
   consumer that would rather offer a disambiguation page than a 404.

5. **Identifiers are readable, and stable within a major version.** They are meant to be
   cited and typed, which is why they carry the source's own type, number and year rather
   than an opaque key — and it is that readability that forces (2) to name a discriminant
   instead of hashing one in. Changing a country's identifier rule breaks every URL a
   consumer has published, so it is a major version change for that country and its
   README MUST record it. Consumers are expected to redirect, not to guess.

### Directory layout

A file's path is a template, and the repo states it in `.legalize.yml`. A consumer fills
the template in and gets the path — no listing, no guessing, no rule hardcoded per repo:

A placeholder is one of two things:

**Derived values**, which this spec defines and every repo may use:

| Placeholder    | What it is                                                             |
| :------------- | :--------------------------------------------------------------------- |
| `{directory}`  | The directory holding the file — see [Directories](#directories).       |
| `{identifier}` | The law's `identifier`, verbatim.                                       |
| `{id_sha1_2}`  | The first two hexadecimal characters, lowercase, of the SHA-1 of the identifier's UTF-8 bytes. 256 buckets. |

**Frontmatter fields**, which are any other name: the placeholder is a key of the law's
own YAML frontmatter and its value is used verbatim. `{jurisdiction}`, `{rank}` and
`{series}` are paths a repo may declare without this spec having to anticipate them.

```python
values = {
    "directory": directory,
    "identifier": identifier,
    "id_sha1_2": hashlib.sha1(identifier.encode("utf-8")).hexdigest()[:2],
}
path = entry["path"].format(**{**law_frontmatter, **values})
```

A field costs nothing to specify because the value is written in the file the path names:
a consumer holding a law's metadata rebuilds the path with no country-specific code, which
is what `{directory}` — the `jurisdiction` field under another name — already did.

- **A consumer meeting a placeholder it cannot resolve MUST fail, not guess.** Reach for a
  substitution that raises on a key it was not given — Python's `str.format` does — rather
  than one that leaves the unknown part in place or drops it. A wrong path returns a 404
  for a law that exists, which is the failure this rule exists to make loud.
- **A resolved value MUST be a single path segment.** A publisher MUST reject a value that
  is empty, that contains `/`, `\` or a NUL byte, or that consists only of dots. These come
  from official sources through a country's parser, which is exactly why they are checked
  rather than trusted.
- **A field used in a path SHOULD be one the source cannot revise.** A path built from a
  correctable value moves the file when the value is corrected, and that rename enters the
  history as a change no legislature made. Deriving from the identifier, which is stable
  within a major version, avoids it.
- **Depth is the repo's choice.** Every level makes the tree git rewrites smaller, so there
  is no ceiling to defend.

The two shapes in use today:

```
{directory}/{identifier}.md              fr/LEGITEXT000006069414.md         every repo but pt
{directory}/{year}/{identifier}.md       pt/1998/DRE-1998-315-239980.md     pt (year is a frontmatter field, not derived)
```

`{id_sha1_2}` is defined below and MUST be supported by every implementation, but no
repo shards by it yet — it is the spec's recommended default for a country whose
identifier carries no field as legible as Portugal's `year`.

Test vectors, which every implementation MUST reproduce:

| identifier             | `{id_sha1_2}` |
| :--------------------- | :------------ |
| `BOE-A-1978-31229`     | `bb`          |
| `SFS-1962-700`         | `8a`          |
| `LEGITEXT000006069414` | `0c`          |

#### Directories

A file's `{directory}` is its `jurisdiction` when the frontmatter carries one, and its
`country` otherwise. It is stated in the file and never inferred from the file's own
path, so a consumer holding a law's metadata computes the whole path without listing the
repo — which is also why the manifest need not enumerate every directory.

#### Sharding

**Sharding — `{id_sha1_2}` — is RECOMMENDED for every directory.** Git rewrites a
directory's whole tree on every commit that touches it, so a flat directory costs
`commits × entries` in stored trees, paid at bootstrap, on every push, and by every
consumer that walks the history. Sharding does not reduce that cost; it removes the
dependency on corpus size. Measured on a synthetic 20,000-commit history at delta depth
50, one file touched per commit:

| files in the directory | flat | sharded | sharded is |
| ---------------------: | :--- | :------ | :--------- |
|                    100 | 1.3 s · 0.008 GiB | 1.2 s · 0.009 GiB | a wash |
|                    250 | 2.2 s · 0.009 GiB | 1.6 s · 0.009 GiB | 1.4× faster |
|                    500 | 3.9 s · 0.011 GiB | 1.9 s · 0.010 GiB | 2× faster |
|                  1,000 | 7.4 s · 0.016 GiB | 2.2 s · 0.010 GiB | 3× faster |
|                  2,000 | 14.9 s · 0.024 GiB | 2.3 s · 0.010 GiB | 6× faster |
|                  5,000 | 37.4 s · 0.048 GiB | 2.4 s · 0.011 GiB | 16× faster |
|                 10,000 | 77.8 s · 0.079 GiB | 3.1 s · 0.011 GiB | 25× faster |
|                 20,000 | 166.5 s · 0.112 GiB | 2.8 s · 0.011 GiB | 59× faster |
|                 50,000 | 401.3 s · 0.144 GiB | 4.1 s · 0.011 GiB | 98× faster |
|                157,504 | 1508.5 s · 0.257 GiB | 7.9 s · 0.012 GiB | 191× faster |

The sharded column is flat and the other one is not, so there is no size at which
sharding starts to pay: it is 2× faster at 500 files and 191× at 157,504, and the pack it
produces stops growing at all. **There is also no size at which it costs more.** Below
about 250 files it stops gaining — 100 files is 1.2 s against 1.3 s — but it never turns
into a penalty, which is why a repo may shard every directory it has without measuring
the small ones first.

Raising git's delta depth is not a substitute. Measured on the same 157,504-file case,
`--depth=500` took the flat pack from 0.257 GiB to 0.036 GiB but left the time at
1416.4 s: it compresses what a flat directory produces without producing less of it.
Sharding is still 179× faster than that and 3× smaller.

At the top end it stops being about speed. Measured on a real corpus of 171,735 files in
one directory: an 8 MB tree per commit, a 3 h 22 min commit phase, ~27 minutes of
enumeration per push, and a pack above GitHub's 2 GiB ceiling — the repo could not be
pushed at all. The same corpus sharded is a ~47 KB tree per commit and one push.

Sharding is a recommendation and not a requirement because the layout is not part of the
published data: no public URL contains it, and a consumer reads it from the manifest. But
changing a directory's template rewrites every path under it, so a country adopts it on a
full rebuild, not in place. That a repo may declare a different template per group of
directories is what lets it rebuild the directory that needs it and leave the rest alone.
#### Choosing a shard key

A shard key has to exist for every file and never change. `{id_sha1_2}` is the one key
that meets both for any corpus, with no knowledge of the country, which is why it is the
default answer and why it is a derived value rather than a field.

| Key | Always present? | Immutable? | Even? |
| :--- | :--- | :--- | :--- |
| `sha1(identifier)[:2]` | yes | yes — it inherits the identifier's own guarantee | yes: on a real 21,517-law corpus the busiest bucket is 1.28× the mean |
| A year carried by the identifier | only where the country's identifiers carry one | yes — identifiers are stable within a major version | uneven, but bounded: on a real 171,737-law corpus the busiest year is 3.1× the mean |
| Year of `publication_date` | no — sources leave dates out | **no** — a corrected date moves the file | as above |
| `rank` / type of law | yes | **no** — free-form and routinely corrected between rebuilds | **no** — one or two values hold most of a corpus. Measured on the same corpus: the busiest type is 29.8× the mean and holds 49 % of the files |
| A prefix of the identifier | yes | yes | **no** — identifiers of a country share their prefix by construction |

The two columns that decide it are the first two. A key that is sometimes absent needs a
fallback bucket, and a key that can be corrected turns a metadata fix into a file rename —
a change to the history that no legislature made.

Evenness matters less than it looks. The cost git pays is the size of the tree it rewrites,
so what a shard key has to do is bound that size, not equalise it: a 3.1× spread over 74
buckets is a different thing from a 29.8× spread over 61, where one bucket holds half the
corpus and the sharding has bought almost nothing.

A key that reads as navigation — a year, a type — is a legitimate choice where it is
immutable, and a browsable tree is worth something. It is not a substitute for the listing
a reader actually wants, which the metadata already supports and which no directory layout
can do as well.

### Text state

A law file's body is not always the law as it stands today. Three cases exist across
these repos, and every file settles which one it is — two of them by saying so, and the
third by saying nothing.

```yaml
text_state: "as_enacted"
last_amendment: "2243011"
```

| Value | The body is | `last_updated` means |
| :--- | :--- | :--- |
| `point_in_time` | the law as in force on `last_updated` | the date this version took effect |
| `current` | the latest consolidated text published by the source, whatever the commit's date | the date of the most recent amendment recorded |
| `as_enacted` | the act as originally published; amendments are **not** incorporated | the date of the most recent amendment recorded |

Rules:

- **If `text_state` is absent, the file is `point_in_time`.** The field is only emitted
  when there is something to warn about, so files that already state the law correctly
  never change.
- `text_state` is a core field, not a country extension. It must reach every consumer of
  the data, including the free tier of any API built on these repos.
- `last_amendment` is the official identifier of the most recent amending act whose date
  is known; an amendment listed in `undated_amendments` (see [Coverage](#coverage)) is not
  it. It is required on an `as_enacted` file **that has been amended**, and omitted on one that has
  not — an act nobody has touched has no most recent amendment, and that is the ordinary
  case, not the corner: 70 % of a real 171,734-file `as_enacted` corpus is in it. Where a
  publisher omits the field, `last_updated` equals `publication_date`, and the two
  together say "never amended" without inventing an identifier to say it with.
- `last_amendment` is also what makes two amendments published on the same date produce
  two commits instead of one.
- When `text_state` is `current` or `as_enacted`, the body must open with the notice
  below, in English, immediately after the H1 title.

The notice is **static**: byte-identical in every file and every commit of a country. It
carries no dates, counts or names — those live in the frontmatter, where they can change
without rewriting the text.

For `as_enacted`:

```markdown
> **This is the law as enacted. Amendments are not incorporated below — each one is
> a separate file in this repository and a commit in this file's history.**
```

For `current`:

```markdown
> **This file always contains the latest consolidated text published by the source.
> It is not the text as it stood on the date of any given commit.**
```

### Amending acts

Where a source publishes acts and never a consolidated text (`as_enacted`), each amending
act is its own file, with its own `identifier`. The act is published once and never copied
into, or split across, the laws it touches.

**The commit trailers are the record of what amended what**, and they always exist. Each
(act, law) pair produces one commit on the amended law, carrying `Source-Id` of the act
and `Norm-Id` of the law. Grouping commits by `Source-Id` reconstructs which laws an act
changed; grouping by `Norm-Id` reconstructs a law's amendment history.

An act MAY also carry the same relation forwards in its frontmatter, as a convenience for
a consumer that has the file but not the history:

```yaml
amends: ["2000123", "2000456"]
```

- **`amends` is OPTIONAL.** The largest `as_enacted` corpus here publishes 171,734 files
  and none of them carry it; the trailers carry the relation instead, and nothing is lost.
- **It is a YAML list of `identifier` values as this repo names them** — never the source's
  own citation strings, and never one string with separators inside it. A consumer resolves
  each entry to a file in this repo, which it cannot do with `lei:123/2020`.
- **It MUST be complete, or absent.** A list capped at a length, or at a count, cannot be
  told apart by a consumer from a short one, so it reports an act as amending three laws
  when it amended four hundred. A publisher that cannot emit the whole list omits the
  field, and the trailers still answer the question correctly.

### Commit format

```
[type] Title — articles affected

Source-Id: REFORM-ID
Source-Date: YYYY-MM-DD
Norm-Id: LAW-ID
```

Types: `[bootstrap]`, `[reform]`, `[new]`, `[repeal]`, `[correction]`, `[fix-pipeline]`

Two more trailers are optional, for a source that dates the entry into force of each
change:

- `Effective-Date: YYYY-MM-DD` — the day the change this commit records takes effect. One
  act that takes effect in stages is one commit per stage, with the same `Source-Id` and
  `Source-Date`.
- `Commencement: pending` — the change is published and its wording is **not** in this
  commit, which leaves the file as it was. When it takes effect, a second commit with the
  same `Source-Id`, `Source-Date` and `Effective-Date`, and without this trailer, brings the
  wording in. A consumer MUST NOT read the text of a pending commit as the amended law, and
  MUST count the two commits as one change.

### History

**A repo's git history is the corpus's version history.** Each law's file carries one
commit per version its source publishes — except a version listed in its
`source_version_gaps` (see [Coverage](#coverage)) — and a repo whose history is a single
import does not conform. Such a repo has the text of every law and no record of when it said what,
which is the one thing it offers over a folder of files.

This is not a shortcut that can be taken back later. Two corpora here were published
without history and both had to be rebuilt from nothing rather than amended: one of 86,000
laws, and one that reached production with 109,944 laws and a single reform between them.
A rebuild changes every commit hash, and it changes identifiers whenever the rule that
generates them is corrected in the same pass — so every URL a consumer has published
breaks at once. Building the history before the first push costs an order of magnitude
less than adding it after.

**Order is per file, not per repo.** `git log -- {path}` MUST return that law's versions
oldest first. The repository-level sequence carries no meaning at all: a publisher writes
laws in whatever order is convenient — parallelised, batched, alphabetical — so two laws'
commits interleave freely. A consumer MUST NOT read repo-wide commit order as
chronological. `Source-Date` dates a change; position does not.

### Coverage

**A repo says how much of its source it holds, and what it left out.** A gap that is
written down is a known limit of the corpus; a gap that is not is a wrong answer nobody
can see. This section forbids silent omission, not omission.

A publisher MUST first try to read every version faithfully, and MUST NOT publish text it
cannot place — a gap is the alternative to misplaced or invented text, never to effort. A
fetch that times out, a rate limit or a network error is a failed run to retry, not a
gap.

| Field                 | On             | Value |
| :-------------------- | :------------- | :---- |
| `source_version_gaps` | a law          | The versions its source publishes that the file's history omits. |
| `undated_amendments`  | a law          | The amending acts its source cites whose effect the publisher cannot date. |
| `coverage.json`       | the repo root  | What the repo holds, measured against the source's index. |

- **`source_version_gaps`** is a JSON array, written as a string, of objects with `date`
  (the version's date as the source catalogues it, ISO 8601), `reason`, and `sha256` (of
  the source bytes that could not be read). `norm_id` and `url` MAY be added. The law's
  other versions are published as usual.
- **`undated_amendments`** is a JSON array, written as a string, of objects with
  `source_id` and `reason`. `provision` and `basis_source` MAY be added. See
  [Dates](#dates).
- **`coverage.json`** is written with every publication:

  ```json
  {
    "spec_version": "0.5",
    "as_of": "2026-10-19",
    "source_index": "Irish Statute Book, Acts by year",
    "discovered": 4115,
    "published": 9012,
    "excluded": [{ "identifier": "IE-1937-act-38", "reason": "…" }],
    "laws_with_version_gaps": 3,
    "version_gaps": 4,
    "laws_with_undated_amendments": 9,
    "undated_amendments": 12
  }
  ```

  `discovered` counts the laws the source's index lists, and `published` the law files
  in the repo — more when a repo also publishes the acts its laws cite. Every law the repo
  set out to publish and did not, discovered or cited, appears in `excluded` with its
  reason. The counts are measured from the repo and the index at publication, never copied
  from prose. Like the manifest, the file is repo metadata, not a legislative record: it
  carries no `Source-Date` trailer, so history sync ignores it.

A consumer MUST NOT present a repo as complete when its `coverage.json` lists an exclusion
or a gap, and SHOULD show a law's own gaps where it shows that law. A publisher SHOULD
report a run as failed when it records a kind of gap it had not recorded before, after
publishing everything publishable, so every new kind is reviewed rather than accumulated.

### Dates

**`Source-Date` is the legal date. A commit's git author date mirrors it and is not
authoritative.**

- `Source-Date` is the date the **source** attaches to the change the commit records:
  the date that act was published officially. It is not the date the commit was created,
  and it is not the date the text enters into force — that is a property of the norm and
  belongs in the frontmatter, or in the `Effective-Date` trailer, if a country tracks it.
- A commit's author date MUST be its `Source-Date`. Where git cannot represent that date
  it is clamped to `1970-01-02`, and `Source-Date` remains the authority. Norms older
  than the Unix epoch are ordinary in every corpus here, so a consumer that reads git
  author dates as legal dates will be wrong about them, silently and without a 404 to
  show for it.
- **A change with no date carries no `Source-Date` trailer.** When the source states no
  date, the trailer is omitted rather than filled with a floor value, and the commit's
  author date is the norm's `publication_date`. An undated change is not a dated reform,
  and a consumer keyed on `Source-Date` is right to skip it.
- **An amending act whose effect cannot be dated is not a commit.** When the source cites
  an act it cannot date — the act is unreadable, states no date, or is dated before the
  law it is said to amend — the law lists it in `undated_amendments` (see
  [Coverage](#coverage)) instead. A commit placed at a guessed date would break the order
  §History requires; the text it changed still reaches the file through the next dated
  version.
- **`Source-Date` MAY be in the future**, and such commits are valid: a norm entering
  into force years from now is published today carrying that date. Bootstrap writes norms
  in their own chronological order, so a freshly built repo opens with a run of
  future-dated commits at its tip — dozens in a row is normal.
- **A consumer computing corpus freshness MUST take the most recent `Source-Date` that is
  not in the future.** Taking the maximum outright makes a repo look permanently up to
  date and stops its own daily updates; seven countries were frozen for months by exactly
  this.

### Git identity

**Author and committer are both the pipeline's own identity** — `Legalize
<legalize@legalize.dev>`, or whatever a fork configures — and never the person who
happened to run it.

These commits are generated, and they get regenerated: a corpus is rebuilt when a parser
improves or an identifier rule is corrected. A rebuild has to be able to produce the same
history, and an author taken from whoever ran it makes every commit hash depend on which
machine did the run. The identity is metadata about the pipeline, not authorship of the
law: the author of a law is the legislature, and that is recorded in the file, not in
git.

### Repository

One repo per country: `legalize-{code}` (e.g., `legalize-es`, `legalize-kr`, `legalize-de`).

Community contributions may live under the contributor's GitHub account (e.g., `9bow/legalize-kr`) and be listed in the hub.

## Flexible (per country)

Each country decides and documents in its own README:

- **What is a "law"?** Each legal system defines its own unit. Spain: individual law (BOE ID). France: consolidated code. Korea: act + decree + ordinance grouped. Sweden: individual statute (SFS number).
- **Rank values.** Free-form string. Spain: `ley`, `constitucion`, `real_decreto`. France: `code`, `loi`, `ordonnance`. Sweden: `lag`, `balk`, `forordning`. Korea: `법률`, `대통령령`, `부령`. UK: `public-general-act`, `statutory-instrument`.
- **How many directories and what they mean.** One per country is the common case; a
  country that partitions by jurisdiction has one per jurisdiction (`es`, `es-pv`, …), and
  the UK has one per legal jurisdiction. Each file names its own, and the manifest names
  any whose shape differs from the rest. What is no longer free is the shape *inside* a
  directory — see [Directory layout](#directory-layout).
- **Additional frontmatter fields.** Add whatever is useful for your legal system.
- **Language.** Each country's content is in its original language. Code, commit types, and trailer keys are in English.

## Versioning

This spec follows semantic versioning, and a repo states the version it conforms to in
`.legalize.yml`.

- **Major** — anything that changes where a file lives or what it is called: a
  directory's path template, a country's identifier rule, a removed or renamed frontmatter field. Every
  consumer's URLs break, so a major version is announced in the hub repo before it lands
  and the country repo carries redirect notes in its README.
- **Minor** — new optional fields, a new derived placeholder, new `status` or commit
  types, new normative text that no existing conforming repo violates. A repo using a
  frontmatter field the spec never named is not a spec change at all — that is what the
  open half of the vocabulary is for.
- **Patch** — wording.

v1.0 is reached when at least one repo conforms to this document end to end: manifest
written, path template implemented in publisher and consumer alike, and the dates clause
holding. Until then the `early-stage` notice in each country repo is the honest one.

### Changelog

- **v0.5** — Adds §Coverage. A version the publisher cannot read faithfully may be
  omitted, but only as a recorded gap (`source_version_gaps`); an amending act whose
  effect cannot be dated is listed (`undated_amendments`) rather than committed at a
  guessed date; and `coverage.json` measures what the repo holds against the source's
  index. Names the optional `Effective-Date` and `Commencement` trailers. §History excepts the versions a law lists as gaps, §Dates says an undatable
  amendment is not a commit, and `last_amendment` names the most recent *dated* one. Every
  v0.4 repo still conforms; the fields adopt the shape `legalize-eu` already publishes.
- **v0.4** — What v0.3 left unsaid, and what it said that the corpora do not bear out. Adds
  `.legalize.yml` and `spec_version`, so a consumer discovers a repo's structure instead
  of assuming one. Makes the identifier unique across the repository — what consumers
  that store laws by identifier already need, and what publishers already produce — names
  who supplies the discriminant, and forbids one act overwriting another. Replaces
  free-form directory structure with a path template, declarable per group of directories, whose placeholders
  are either values this spec derives or keys of the law's own frontmatter — so a country
  can choose a shape without a spec change, and a consumer resolves it without
  country-specific code. Recommends sharding. Defines what a file's directory is. States that
  `Source-Date` is the authority, that future dates are valid, and that freshness must
  ignore them. Corrects four claims v0.3 made that the corpora do not bear out:
  `last_amendment` is required only where an amendment exists, both git identities are the
  pipeline's, the two date fields are conditional on the source stating them, and `amends`
  is optional but must be complete rather than capped. Adds §History: a repo's git
  history is its version history and a single import does not conform, and repo-wide
  commit order carries no meaning — both learned the expensive way and until now written
  down only in the pipeline's onboarding playbook.
- **v0.3** — Added `text_state`, `last_amendment` and `amends`, so a file states whether its
  body is the law in force, the latest available text, or the act as enacted. Absent
  `text_state` means `point_in_time`, so no existing file changes meaning. See
  [legalize-pipeline#87](https://github.com/legalize-dev/legalize-pipeline/issues/87).
- **v0.2** — Frontmatter keys, status values, and commit types switched from Spanish to English to match the pipeline (see [legalize-pipeline#52](https://github.com/legalize-dev/legalize-pipeline/pull/52)). Added `annulled`, `expired` status values and `[fix-pipeline]` commit type. Existing commits in country repos retain their original labels (immutable git history).
- **v0.1** — Initial spec.
