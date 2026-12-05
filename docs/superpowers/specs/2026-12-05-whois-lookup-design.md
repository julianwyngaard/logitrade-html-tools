# WHOIS Lookup — design

Date: 2026-12-05
Status: approved by Julz, 2026-12-05

## Intent

Julz wants one page where he types a domain and sees everything the registration system knows
about it. The common facts must be easy to read at a glance. The full structured record sits below
for the granular detail. He also wants to hold several domains open at once, share that set as one
link, and compare them side by side.

The data comes from RDAP (Registration Data Access Protocol), the official successor to WHOIS. It
returns JSON over HTTPS and its servers allow browser requests, so the tool needs no backend.

## Goals

- Look up any domain whose TLD has an RDAP server, straight from the browser.
- Show the common facts in plain English: registrar, dates, status, nameservers, DNSSEC, contacts.
- Show the complete raw record(s) underneath, copyable.
- Hold up to 10 domains as tabs; one share link carries the whole set.
- Compare all open tabs in one table.
- Say exactly why when a lookup cannot be answered.

## Non-goals

- IP address and network-number (ASN) lookups.
- Falling back to old port-43 WHOIS for TLDs without RDAP (a browser cannot do it).
- Availability checking, expiry monitoring or alerts.
- Ticking a subset of tabs to compare. Compare uses every open tab; close a tab to leave it out.
- A history of past lookups beyond the open tabs.

## Anti-goals

- Never claim a domain is "available". A missing record only means no registration was found.
- Never show a guessed or partial result as if it were complete. If the registrar's record could
  not be fetched, the page says so.
- Never fire a burst of lookups the user did not ask for.

## Constraints

- Everything in `AGENTS.md` and `STYLE.md` applies: single file `whois-lookup.html` at the repo
  root, built from `docs/tool-template.html`, shared `tools.css`, no dependencies, state in query
  params, canonical status strings, one breakpoint at 640px.
- No external library is needed.
- Every value from an RDAP server is untrusted: render with `textContent`, never `innerHTML`.
  Only follow server-supplied links that are `https:`.

## Identity

| Field | Value |
|---|---|
| slug | `whois-lookup` |
| name | `WHOIS Lookup` |
| category | `networking` |
| description | `Look up domain registration details (registrar, dates, status, nameservers, contacts) via RDAP, the successor to WHOIS. Shareable via URL.` |

The name says "WHOIS" because that is the word people search for. (Claude's call.)

## Approaches

How the tool finds the right RDAP server for a domain:

1. **`rdap.org` redirector.** One request; `rdap.org` redirects to the registry. Least code, but it
   relies on a volunteer-run service with rate limits, and its failures are vague.
2. **IANA's official list (chosen by Julz).** Download `https://data.iana.org/rdap/dns.json`
   (71 KB, 1,205 TLDs, allows browser requests), cache it for 24 hours, then query the registry
   directly. No middleman, and the tool can say exactly "`.xx` has no RDAP server".
3. **Hardcoded server list.** Dropped: it goes stale.

Chosen: 2, because clear failure messages matter for a tool whose coverage has gaps.

## How a lookup works

1. **Clean the input.** Accept a bare domain, a URL, or an email address and reduce it to a
   hostname. Lowercase it, strip a trailing dot, and convert international names to their ASCII
   (`xn--`) form using the browser's `URL` parser. Reject anything that is not a valid hostname
   with a dot in it.
2. **Find the server.** Load the IANA list (from the cache if under 24 hours old). Pick the entry
   whose TLD is the longest match for the end of the hostname. No entry means the lookup ends
   with "No RDAP server for `.xx`". An entry whose only addresses are `http://` (two exist today)
   gets the same message, because a secure page cannot call them.
3. **Ask the registry.** `GET {server}domain/{name}`.
   - `200`: this is the registry record. If the record's own `ldhName` differs from the name
     asked for (some registries answer `www.google.com.br` with the record for `google.com.br`),
     the tab is renamed to it and a note says
     "Showing `google.com.br`, the registered domain for `www.google.com.br`".
   - `404` or `400`, and the name has more than two labels: drop the leftmost label and try again.
     This is how `www.bbc.co.uk` ends up at `bbc.co.uk` without a list of public suffixes. Some
     registries (Public Interest Registry for `.org`, Identity Digital) answer a subdomain with
     `400` rather than `404`, so both count. The tab is renamed and the same note is shown.
   - **A shorter name only counts if its record has a `registration` event.** Shared suffixes such
     as `co.uk` and `com.br` answer `200` but have no registration date, so an unregistered
     `something.co.uk` must not turn into a result for `co.uk`. When the shorter name answers
     without a registration event, the result is "No registration found for `something.co.uk`".
     This check applies only to names reached by shortening, never to the name the user typed.
   - `404` or `400` with nothing left to drop: "No registration found for `name`" (for `400` on a
     two-label name: "The registry rejected `name` as not a valid domain").
   - `429`: "The registry is rate limiting requests — try again shortly".
   - Any other status: "The registry returned an error (`status`)".
   - Network failure or blocked request: "Could not reach `host` — it may be down or may not allow
     browser requests". (A browser cannot tell these apart.)
4. **Ask the registrar.** If the registry record has a link with `rel: "related"` and an RDAP
   content type, fetch it. This second, fuller record usually carries the contacts. If the fetch
   fails, keep the registry record and show a note: "The registrar's record could not be loaded".
5. **Merge for display.** The registry is the authority for dates, status, nameservers and DNSSEC.
   The registrar record fills in contacts and anything the registry left out. Both raw records are
   shown untouched.

Each request has a 10-second timeout.

Coverage is patchy for country-code TLDs. On 2026-12-05 the IANA list had no entry for `.io`,
`.de`, `.co`, `.me`, `.us`, `.eu`, `.ch`, `.it`, `.es`, `.nz`, `.jp`, `.cn`, `.ru` or `.se`. Those
get "No RDAP server for `.xx`". All generic TLDs (`.com`, `.org`, `.dev`, `.ai`, `.xyz` …) and
`.uk`, `.au`, `.fr`, `.nl`, `.ca`, `.br`, `.in`, `.no` are covered.

Verified on 2026-12-05: Verisign (`.com`), Public Interest Registry (`.org`), Nominet (`.uk`),
MarkMonitor and Cloudflare registrar servers all send `Access-Control-Allow-Origin: *`, including
on a `404`.

## What the user sees

### Page chrome

```
← All Tools
WHOIS Lookup
Enter a domain to see who registered it, when, and how it is set up.

[ example.com                         ]
[Look up] [Share URL] [Clear]

( google.com × ) ( github.com × ) (● wikipedia.org × )        [Compare]
```

- One text input with `example.com` as its placeholder. It has focus on load when there are no
  tabs. `Enter` submits.
- The input accepts several domains separated by spaces, commas or new lines, and opens a tab for
  each. Only the last one is looked up straight away. (Claude's call: it makes the compare view
  usable without ten separate lookups by hand.)
- **Look up** is the primary button. No lookup fires on a first visit; there is no sample.

### Tabs

- A row of pills built on the shared `.chip` component, with tool-scoped CSS for the selected
  state and the close button. Each pill is the domain name plus an `×` button
  (`aria-label="Close google.com"`).
- Looking up a domain adds a tab and selects it. Looking up one that is already open selects it
  and fetches it again, which is how the user refreshes a result.
- A pill shows its state without colour alone: a small text marker for loading, failed, and not
  yet fetched.
- Cap of 10. An eleventh lookup is refused with the status message
  "10 domains open — close one to add another".
- Closing the selected tab selects its neighbour. Closing the last tab returns to the empty page.
- Results live in memory for the life of the page, so switching tabs is instant.

### Single-domain view

```
wikipedia.org                                             [Copy summary]
Registered 25 years ago with MarkMonitor Inc. Expires in 3 weeks.   [Expires soon]

REGISTRAR      MarkMonitor Inc. · IANA ID 292
REGISTERED     13 Jan 2001   (25 years ago)
EXPIRES        26 Dec 2026   (in 3 weeks)
UPDATED        9 Dec 2025    (12 months ago)
STATUS         Transfer locked · Delete locked · Update locked
NAMESERVERS    ns0.wikimedia.org                                [Copy]
               ns1.wikimedia.org
               ns2.wikimedia.org
DNSSEC         Not signed

CONTACTS
Registrant     Redacted for privacy
Technical      Redacted for privacy
Abuse          abusecomplaints@markmonitor.com · +1 208 685 1750

Sources: rdap.publicinterestregistry.org (registry) · rdap.markmonitor.com (registrar)
Registry data last refreshed 4 Dec 2026, 20:04 UTC          DNS records →

▸ Raw registry record    [Copy]
▸ Raw registrar record   [Copy]
```

- **Headline sentence**: one plain line built from the facts, so the answer to "what is this
  domain's situation?" is readable without scanning the table.
- **Expiry badge**: `Expires soon` (warning) when 30 days or fewer remain (the dates in these
  sketches are made up to show it), `Expired` (error) when the date has
  passed or the status says the domain is in a redemption or pending-delete period. No badge
  otherwise.
- **Dates**: shown as `13 Jan 2001` with a relative phrase; the full ISO timestamp is in the
  `title` attribute. Events map as: `registration` → Registered, `expiration` → Expires,
  `last changed` → Updated, `last update of RDAP database` → the "last refreshed" line.
- **Status**: the standard codes are translated (`client transfer prohibited` and
  `server transfer prohibited` both become "Transfer locked", shown once). The original codes are
  in the `title` attribute and in the raw record. An unrecognised code is shown as it came.
- **Nameservers**: lowercased, trailing dot removed, one per line, one Copy for the list.
- **Contacts**: one line per role the records contain (registrant, administrative, technical,
  billing, abuse), showing whichever of name, organisation, email, phone and address are present.
  A contact counts as redacted when its values contain `REDACTED`, when it carries a redaction
  remark, or when it is empty; it then reads "Redacted for privacy".
- **Sources** names the servers that answered. **DNS records →** links to
  `dns-lookup.html?domain={name}`.
- **Raw records** are native `<details>` sections, closed by default, each holding pretty-printed
  JSON in a monospace block with its own Copy button. The registrar section is absent when there
  was no registrar record.
- A row with no data is left out rather than shown empty.
- **Copy summary** copies the friendly facts as plain text.

Failure and "no registration found" results use the same card area with a plain sentence and, for
"no registration found", the line "This does not guarantee the domain is available."

### Compare view

```
                google.com       github.com       wikipedia.org     [Copy table]
REGISTRAR       MarkMonitor      MarkMonitor      MarkMonitor
REGISTERED      15 Sep 1997      9 Oct 2007       13 Jan 2001
EXPIRES         14 Sep 2028      9 Oct 2027       26 Dec 2026 ⚠
UPDATED         9 Sep 2019       …                …
STATUS          …                …                …
NAMESERVERS     …                …                …
DNSSEC          Not signed       Not signed       Not signed
REGISTRANT      Redacted         Redacted         Redacted
```

- **Compare** is a toolbar-style button on the tab row. It is shown only when two or more tabs are
  open. Pressing it fetches every tab not yet fetched, at most three requests in flight at a time,
  and shows one column per tab in tab order. Columns fill in as results arrive.
- A domain that failed keeps its column, with the reason in it.
- Each column heading is a button that leaves the compare view and opens that domain's tab.
  Clicking any pill does the same. While comparing, no pill is marked as selected and the Compare
  button shows as active.
- The table sits in `.scroll-x`, so it scrolls sideways on a narrow screen.
- **Copy table** copies it as tab-separated text, which pastes cleanly into a spreadsheet.
- Raw records are not shown here.

## State

**URL** (written by Share URL only, via `history.replaceState`, as in the template):

- `domains` — comma-separated hostnames, in tab order.
- `active` — the selected domain. Left out in compare view.
- `view=compare` — present only in compare view.

Example: `?domains=google.com,github.com&active=github.com`

On load every value is validated: each name must be a valid hostname, duplicates are dropped, the
list is cut at 10, `active` must be in the list (otherwise the first tab), and `view=compare`
needs at least two domains. Bad values fall back silently.

**Loading from a URL or from storage** fetches only the selected tab, or every tab when the view
is compare. Other tabs load when clicked.

**localStorage**

- `whois-lookup-state` — `{ domains, active, view }`. Names only; results are always fetched fresh.
- `whois-lookup-servers` — the IANA list and the time it was fetched, reused for 24 hours. If the
  list cannot be downloaded and a stale copy exists, the stale copy is used.

Precedence on load: URL → localStorage → empty page with the input focused.

**Clear** closes every tab, empties the input and status, removes `whois-lookup-state` (the server
list cache stays), resets the URL and shows `Cleared`.

## Left to the builder

- Exact markup and tool-scoped CSS, within `STYLE.md`.
- The wording of relative dates and the full set of status-code translations.
- Accessible tab semantics (`role="tablist"` or plain buttons with `aria-pressed`).
- How the loading state is drawn.
- Internal structure of the script.

## Verification

Per `AGENTS.md`, in a browser at about 1200px and 600px, against real registries:

- `google.com` (registry + registrar records), `bbc.co.uk` (registry only), `www.bbc.co.uk`
  (shortens to `bbc.co.uk`), `www.wikipedia.org` (shortens after a `400`), an unregistered `.com`
  name and an unregistered `.co.uk` name (both "no registration found", never a result for
  `co.uk`), `example.de` (no RDAP server), and nonsense input.
- Tabs: add, switch, close, cap at 10, paste several at once.
- Compare with one failing domain in the set; Copy table.
- Share URL round trip for both views; malformed `domains`, `active` and `view` values.
- Clear; reload restores tabs from storage; focus rings on every control.

Decided by Julz: browser verification only, driven with Playwright against real registries. No
test runner is added to the repo.
