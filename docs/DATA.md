# How the data works

Every page in this repository is generated from the files under `data/`. To change a page, change the data and run the generator. Do not edit a generated file by hand: the check on every pull request compares each one with what the data produces.

## The files

| File | What it holds |
|---|---|
| `data/taxonomy.yaml` | The groups, domains, and sections; the list of kinds and costs; the rows of the front page's "Start here" table; the names of the library's hub pages |
| `data/resources/<domain>.yaml` | One record for each resource in that domain. The file name is the domain id |
| `data/compact.yaml` | The compact bookmark set: folders, subsections, and for each link a resource id and the label to show |
| `data/compact.lock` | The SHA-256 that `LINKS.md` and `bookmarks.html` must have |
| `data/link-check-ignore.yaml` | Addresses the link check skips, each with a reason and the date it was last opened by hand, and the largest share of the catalog the list may cover |
| `data/original-292.tsv` | The links this collection began with, kept so that the validator can confirm each one still maps to a record |

A domain that names a `library_hub` gets a line on its page that links the matching hub of the TeamStarWolf library, at `https://library.teamstarwolf.com/#/hubs/<name>`. That site answers any address under `#/` with status 200, so the link check cannot tell a wrong hub name from a right one. `library_hubs` in the taxonomy lists the names the library has, and `scripts/validate.py` rejects any other. When the library adds or renames a hub, change that list in the same pull request.

## The record

```yaml
- id: epss
  name: "Exploit Prediction Scoring System (EPSS)"
  url: "https://www.first.org/epss/"
  publisher: "FIRST"
  section: prioritization
  kind: standard
  cost: free
  description: "Model that estimates the probability a published CVE will be exploited in the wild in the next 30 days; use it to rank remediation work."
  checked:
    date: "2026-11-25"
    status: 200
    final: "https://www.first.org/epss/"
    how: script
```

| Field | Rule |
|---|---|
| `id` | Lower-case slug, unique in the whole catalog, never reused |
| `name` | The resource's own name as its page states it on the day it is checked |
| `formerly` | An earlier name, when the resource was renamed or changed hands |
| `url` | The address after redirects, or the permanent address the page itself tells readers to bookmark, with a note. It follows the address rules below |
| `previously` | Earlier addresses of the same resource, so that old links stay accounted for. They follow the same address rules |
| `publisher` | The organization that runs the resource today, as the page's footer or about page states it. See Publisher below |
| `section` | A section id of the domain the file belongs to |
| `also_in` | Other places to list the resource, each written `domain/section` |
| `kind` | One id from `kinds` in the taxonomy |
| `cost` | One id from `costs` in the taxonomy, taken from the resource's own pricing or sign-up page. See Cost below |
| `maintenance` | Only for a resource that is no longer developed: a `state` and, where known, the date `since`. See Maintenance below |
| `description` | One sentence of at most 25 words: what it is and when you reach for it. Written from the page, in your own words, with no adjectives that sell and no count the page will outgrow (rules, tools, lists). A version number, a date, or a limit of the tool can stay |
| `checked` | `date` the address was opened; the HTTP `status` and `final` address that came back; `how` it was opened: `script`, `browser`, or `blocked` |
| `status` | Omitted for a shown record. `retired` when the resource has gone; `unverified` when the address could not be read, or when the page is held out for safety (see below). Both need `notes`, and neither is shown on a domain page |
| `replaced_by` | For a retired record, the id of the record that took its place |
| `notes` | What a maintainer needs to know: a login wall, the date of the last commit, what was read when the address itself was blocked. Notes stay in the data and are not shown on a page |

### Own words

A description is the catalog's own sentence. It may not share a run of five or more consecutive words with what the page says about itself: its meta description, its title, its first heading, or its opening paragraphs. The resource's own name is excepted, and so are its former name and its publisher: a shared run counts unless those names account for every word of it. "The", "a", and "an" in front of a name are not counted.

An opening paragraph is any paragraph or list item of five or more words, however short: a six-word first line counts. The check reads them until it has read eight that are 40 or more characters long, so short lines do not use up the opening.

Write the sentence from what the page covers: its sections, its table of contents, what the tool does. Do not start from the page's summary line and change words. A review finding quotes the page as evidence; the description that follows from it still has to be yours.

`python scripts/check_links.py --wording` measures this for every shown record and exits 1 if any description is over the threshold. `--only domain-id,domain-id` limits it to the domains you changed. It needs the network, so it is a required step before a pull request and a weekly report, not a check on every push.

What the check does not do:

- It excepts a run only when the record's own name, former name, and publisher account for every word of it, articles aside. Name words in the middle of a copied run do not shorten the run: five shared words with the name among them are still five shared words. No other name is excepted; if another product's or body's name of five or more words trips it, reword around the name.
- It cannot read a page that needs a browser. It lists those pages; open each one and compare by hand.
- It finds copied runs of words. It does not find a sentence that follows its source with one word in five changed, so read the two side by side as well.

### Publisher

The publisher is the organization that runs the resource today, as the page's footer or about page states it. A brand is not a publisher: a news site's footer usually names the company that owns it. When the footer or the about page names someone other than the brand, say in `notes` which page settled it. After an acquisition, that is the current owner in the form the page gives, such as "Wiz (part of Google Cloud)". Use the project's own name only when the page names no organization. For a repository under a personal account, give the person's display name with the account name in parentheses, such as "Ronnie Flathers (ropnop)", both read from the account's profile. The same holds for a site that names no operator but links its own source in a repository under a personal account; say in `notes` that the name comes from the repository.

### Cost

Cost covers everything the description names, not only the first page. Do not read it off the landing page: for a service, a news site, a podcast, or a report, open the pricing, subscription, membership, or FAQ page first, and say in `notes` which page settled it.

| Cost | When to use it |
|---|---|
| `free` | No payment, account, API key, or sign-up form for anything the description names |
| `free-with-account` | No payment, but something the description names needs an account, an API key, or a sign-up form |
| `freemium` | A free tier or edition exists, with or without an account, and paid plans add more |
| `paid` | Paid only. A time-limited trial does not change this |
| `unconfirmed` | The pricing page could not be opened. Allowed only with `checked.how: blocked` |

If a description says a service can be searched in a browser and queried through an API, and the API needs a free key, the cost is `free-with-account`. When that cannot be said in the sentence, put the detail in `notes`.

A newsletter, a mailing list, or a forum is `free` when it can be read on the web with no form: issues published as pages, an open archive, threads that open without signing in. Open an issue or the archive on the day and say in `notes` which one. An account needed only to post or to join does not change the cost, as long as the description does not name posting or joining. A feed (RSS, Atom, CSAF) needs no form.

Delivery by email, an email or alert sign-up, and any subscription that only a form or an account gives are not `free`, so the description of a `free` entry does not name them. When the sign-up is an extra on a resource that otherwise reads with no form, such as a news site's email edition or an advisories page's alerts, leave it out of the sentence, keep `free`, and say in `notes` what the form asks for. The words vary (newsletter, mailing list, subscribe, sign up, notifications, alerts by email), so read the sentence for the thing behind the form and not for one word.

A paid tier makes an entry `freemium` when it adds content or features to what the entry describes: bonus episodes, subscriber-only articles, a larger quota. A paid tier that only removes advertising, or a donation, does not; the entry stays `free` and `notes` says what is sold.

A tool whose maker, steward, or sponsoring company also sells something is judged by the same test: does what is sold add content or features to what the entry describes?

- `freemium` when a page read that day names what the paid offering adds to the tool itself: a hosted or managed version, a commercial edition with more than the free one, paid apps or modules, or a paid layer built on its engine.
- `free` when what is sold is a service around the tool (support, consulting, training, installation), a book, a different product, or a donation. `notes` then say what is offered, and the description does not name it.

The description says which tool the record is about; it does not limit this test. A record is `freemium` when a page read names, for that tool, anything the `freemium` bullet lists, even if the description names only the open-source part. A different product is one that does not include the tool. The same software offered by subscription is not a different product, and it is not a commercial edition with more unless a page read names what the subscription adds.

When the description of a `free` record names something that is sold, decide the cost from the pages first. If the record stays `free`, the description gives way and what is sold moves to `notes`. If the pages make it `freemium`, the cost changes and the description may keep the paid part.

NetBox is the example of `freemium`: its README lists NetBox Cloud and NetBox Enterprise beside the community edition and marks three plugins as for Cloud and Enterprise, and NetBox Labs' pricing page calls NetBox Cloud fully-managed hosted NetBox and lists three plans, each through a sales contact, so the editions NetBox Labs sells add hosting and features. 389 Directory Server is the example of `free`: Red Hat offers Red Hat Directory Server by subscription, the project's documentation page says that product's documents apply to 389 DS as well, the project's FAQ says 389 is not a commercial product, and no page read names anything the subscription adds to the software. So the record is `free`, and its note says what Red Hat offers. Both examples are as their pages read on 2026-12-10.

The evidence is what the record's own page, its README, a page they link, or a page those link with the trail given in `notes` says, read that day. A guide or manual published over several pages counts as one page; `notes` then name the chapter. When no page read names what the paid version adds, the record is `free`.

A lab or tool that cannot be used without deploying into a cloud account that the provider bills is `paid`, even when its code is free: the description says the code is free and names who bills. When the same lab or tool also runs entirely on the reader's own machine, it takes the cost of that local use, and `notes` says what the cloud option needs. A tool that only examines an account the reader already has is not such a lab.

### Events

A conference, a meetup series, or a village is a record like any other. Three fields are read in a particular way.

- **Where and when.** The description says where an event is held and in which part of the year only as its usual place and season, and only when the event's own site shows that for more than one edition or states it. It never gives one year's dates, prices, or deadlines; the link carries those. A season is not called unstated on the strength of the landing page alone: read the site's past-edition pages first. When they show no pattern, or the site has none, the description leaves the season out and `notes` says which pages were read.
- **Cost** describes attending, read on the event's registration, ticket, or FAQ page: `paid` when tickets or registration are sold; `freemium` when the talks can also be watched without paying, live or recorded, or a free way in is offered; look for recordings on the event's own pages and on the channel those pages link before choosing `paid`, and say in `notes` where they are; `free-with-account` when a free ticket must be booked; `free` when no ticket is needed. For an organizer's index of several events, and for an archive of talks, cost describes the page itself, and `notes` says so. A village or track that runs inside a larger event takes that event's cost, and its description says that the event's badge is needed. An event whose cost could not be read is left out until it can be.
- **Publisher** is the organizer, as the event's own site states it: on a legal, privacy, or about page when the footer gives only the event's name. The organizer's own archive or channel of recorded talks is named in `notes`, or is a record of its own when it stands alone.

An event that has ended is recorded as `retired`, with the organizers' own words in `notes`. When the live site is gone, an archived copy of the organizers' page may be cited for those words, with its date. The record stays in the data and is not shown.

### Maintenance

A resource that is still developed has no `maintenance` field. One that is not carries a state, and its row on the domain page then ends with a sentence in italics.

| `state` | When to use it | Sentence on the page |
|---|---|---|
| `archived` | The repository is marked archived by its owner | Archived on February 20, 2026. |
| `maintenance-mode` | The maintainers say it receives fixes only | In maintenance mode. |
| `unmaintained` | The maintainers say it is no longer maintained or developed | No longer actively maintained, as of January 1, 2023. |
| `dormant` | No such statement, but no update for about two years. For a news site, blog, newsletter, or podcast, six months without a new item is enough, because new items are what a reader comes for | Last updated in November 2020. |

A maker's manual for a product that the maker still lists in its shop is not marked `dormant` on age alone: a manual for a finished product may simply be complete. Its `notes` give the date of the manual's newest page and say what the shop showed on the day it was checked.

`since` is written `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`, as precisely as the source gives it. It is required for `dormant` and optional otherwise.

Measure activity by the last commit on the repository's default branch, not by the date of the last push: a push to any branch, including an automated one, moves the push date. `gh api "repos/OWNER/REPO/commits?per_page=1"` returns that commit. For a site, use the newest dated item it lists. Put the date and where it was read in `notes`.

## Address rules

Every address in the data follows these rules: a record's `url`, each address under `previously`, and each pinned `url` in the compact set. They are at least as strict as the rule of the TeamStarWolf project that builds a menu from `LINKS.md`, so an address accepted here cannot break that build.

- It starts with `https://`. One entry, `http://flaws.cloud/`, is served over http only and is allowed by name.
- It is at most 512 characters of printable ASCII, with no space.
- It has none of these characters, which would end a Markdown link, a table cell, or an HTML attribute: `"` `<` `>` `|` `` ` `` `(` `)` `[` `]` `{` `}` `^` `\`. Percent-encode them, as in `%5B` for `[`. It has no HTML entity such as `&amp;` either: write the plain `&`.
- Its host is a DNS name with at least one dot. An IP address in any form, a single-label host, an invalid label, and a punycode (`xn--`) label are rejected.
- It has no credentials before the host and no port.
- Its path has no `.` or `..` segment, plain or percent-encoded, and no encoded slash or backslash.
- It is not a TeamStarWolf address, a link shortener, or an address with a tracking or affiliate parameter.
- It belongs to one record. Two records cannot share an address, whether as `url` or under `previously`.

## Text rules

`name`, `publisher`, `description`, and `formerly` are written into Markdown tables and HTML, so they are plain text:

- Nothing that Markdown or HTML would read as markup: none of the characters `[` `]` `<` `>` `` ` `` `*` `\`, no HTML entity such as `&amp;`, no address (`https://...` or `www....`), no `~~`, no word or phrase wrapped in underscores, and at most one dollar sign.
- No line break, tab, control character, zero-width character, or space other than the ordinary one.
- No emoji, pictograph, arrow, or other symbol outside ASCII, and no dash other than the hyphen.

Letters of any script are allowed. `notes` follow the same rules except the first, because notes are not written into a page. The titles and labels of the compact set are frozen and carry emoji and arrows, so they follow the first two rules and not the third.

## Adding or changing an entry

1. Open the address and read the page. Take the name, the operator, and the cost from the page itself.
2. Add or edit the record in `data/resources/<domain>.yaml`, with today's date and what the request returned in `checked`.
3. Run the checks:

   ```
   python -m pip install --require-hashes -r requirements.txt
   python scripts/validate.py
   python scripts/build.py
   python scripts/build.py --check
   python scripts/check_links.py
   ```

4. Run `python scripts/check_links.py --wording --only <the domains you changed>` and rewrite any description it lists. See Own words above.
5. Run `python scripts/check_links.py --pages` and read every line it prints. An address that answers 200 is not proof that it is the right page: a site can move a list and leave a hub at the old address, or return an empty result for a filter. The check compares each record's name with the page's title and first heading and looks for not-found wording. It cannot read a page that needs a browser, and it cannot tell when a page keeps its name but changes what it offers, so open those by hand.
6. Commit the data and the regenerated pages together.

`scripts/validate.py --self-test` plants one fault at a time and confirms that each is rejected, printing one line per fault. It covers each data rule (a duplicate id, a duplicate address, a 30-word description, a list of 17 links in the compact set, and others), each kind of bad address in each place an address can enter (a record, an earlier address, a pin in the compact set), and each kind of bad text in each field that reaches a page. `scripts/check_links.py --self-test` confirms that the checker fails a dead address, applies the ignore list as written, flags planted wrong pages, and catches planted copied descriptions.

## The compact set

`LINKS.md` is read by another TeamStarWolf project, which builds a menu from it. Its shape is fixed:

- `## ` for a folder, `### ` for a subsection, and one `- [Label](address)` on each line with nothing after the closing parenthesis.
- At most 16 folders, at most 16 subsections in a folder, and at most 16 links in a list.
- https addresses. One entry, `http://flaws.cloud/`, is served over http only.

A link in `data/compact.yaml` normally takes its address from the resource record. A link that carries its own `url` is pinned to that address: this is how the compact set keeps an earlier address until the change is made on purpose. When the compact set changes, update `data/compact.lock` in the same pull request with the two new SHA-256 values (`sha256sum LINKS.md bookmarks.html`).

## Addresses that cannot be read

Some sites refuse automated clients. When an address cannot be opened by the script or in a browser:

- If another page of the same publisher can be read (its feed, its documentation, its vendor site, or its repository), the entry is written from that, `checked.how` is `blocked`, and `notes` names what was read. The row on the domain page is marked \*, and the page's last line counts those rows.
- If nothing can be read, the record gets `status: unverified` and no description. It stays in the data and off the domain pages until someone can open it.

Either way, the address goes on the ignore list with the reason.

## An address that stops answering

An address that answered when its record was written can later stop answering: a timeout, a connection error, or a server error, to the script and in a browser. That is not a site refusing automated clients, and the address does not go on the ignore list. The ignore list is for addresses that answer a person; a failing link check is the truth about this one.

Do not change a record for a short failure: a site can be down for an hour. Act when the address has not answered on any check for at least a day, or sooner when the publisher's own pages say what has happened. Find out which case it is first. The project's repository, issue tracker, or status page often says.

- **An outage.** The record stays listed. `notes` gains a dated sentence that begins "Not answering since", with the date of the first failed check in UTC, what each client received, and what the publisher's own pages say. `checked` keeps the day the address was last opened. When a later check opens the address again, the sentence is removed, or rewritten as a past outage with its dates.
- **Ended.** The publisher says the resource has ended: `status: retired`, with the publisher's own words in `notes`, and `replaced_by` when another record took its place.

A record comes off its page for an outage only on the owner's decision. Taking a curated entry out of view is a removal, however temporary, and the same holds for an address that has stopped answering for good without a word from its publisher. An address that now serves something else is a different case: see Pages held out for safety below.

Neither case changes a link in the compact set, and the link check keeps failing on the address until it answers again. That is the check telling the truth; it is not a reason to hide the record or to list the address as ignored.

## Pages held out for safety

An entry has to be safe to link. When a check finds a sign that a page may have been tampered with, such as a hidden link to an unrelated site in its HTML, the record gets `status: unverified` and `notes` that say what was seen, where, and on what date. It keeps its other fields, stays in the data, and stays off the domain pages until a later check finds the sign gone. Do not open whatever the sign points to.

## The link-check ignore list

`data/link-check-ignore.yaml` names the addresses that the link checks skip. The link check on a pull request and the weekly one both read it, so passing either says nothing about the addresses on it.

```yaml
max_share_percent: 10

entries:
  - url: "https://www.reddit.com/r/"
    match: prefix
    only: ci
    reason: "Returns 403 to GitHub-hosted runners; a desktop network receives a page shell with status 200."
    opened: "2026-11-25"
```

| Field | Rule |
|---|---|
| `max_share_percent` | The largest share of the catalog's published addresses the list may cover. `scripts/validate.py` prints the current share and fails above this number. Raise it only on purpose, in a pull request that says why |
| `url` | The address to skip. It follows the address rules, and it must match at least one address in the catalog or the README |
| `match` | `exact` skips that one address. `prefix` skips every address that starts with `url`, which must then end with a slash so that it cannot match another host or page |
| `only` | Omitted, or `ci`. An entry marked `ci` covers an address that answers a person and `scripts/check_links.py` but refuses requests from GitHub's runners. It is excluded from the CI link check and nothing else |
| `reason` | Why an automated client cannot read the address, as observed |
| `opened` | The date the address was last opened by hand |

Add an entry only after a failure has been observed, and prefer `exact`. `scripts/build.py` writes `.lycheeignore` from this list for the CI link check, anchoring an exact entry at both ends.
