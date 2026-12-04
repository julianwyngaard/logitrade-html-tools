# WHOIS Lookup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `whois-lookup.html`, a single-file tool that looks up domain registration data over RDAP, holds several domains as tabs, and compares them in one table.

**Architecture:** One HTML file at the repo root, built from `docs/tool-template.html`, with inline CSS and JavaScript. The browser downloads IANA's server list, asks the registry, then the registrar, and renders a friendly summary above the raw records. All logic is plain top-level functions so a Playwright check can call them through `page.evaluate`.

**Tech Stack:** Vanilla HTML, CSS and JavaScript. No libraries. Playwright (installed outside the repo) for checks.

**Spec:** `docs/superpowers/specs/2026-12-05-whois-lookup-design.md` — read it first; this plan does not repeat it.

## Global Constraints

- Follow `AGENTS.md` and `STYLE.md` in full: template chrome, canonical status strings, `showStatus`/`copyText` from the template, `addEventListener` wiring, one breakpoint `@media (max-width: 640px)`, tool CSS scoped under a `.whois-…` class, tokens only.
- The `<script>` starts with two `// ABOUTME:` lines.
- Every value from an RDAP server is rendered with `textContent`. No `innerHTML` with server data. Only `https:` server-supplied links are followed or fetched.
- No lookup fires on a first visit. No sample.
- Never use the word "available" about a domain except in the fixed line "This does not guarantee the domain is available."
- Constants: `STORAGE_KEY = 'whois-lookup-state'`, `SERVERS_KEY = 'whois-lookup-servers'`, `SERVERS_URL = 'https://data.iana.org/rdap/dns.json'`, `SERVERS_MAX_AGE_MS = 86400000`, `MAX_TABS = 10`, `MAX_URL_LENGTH = 1500`, `REQUEST_TIMEOUT_MS = 10000`, `EXPIRY_WARNING_DAYS = 30`, `COMPARE_CONCURRENCY = 3`.
- Functions named in an **Interfaces** block are declared with `function` at the top level of the script (not inside `init`, not as `const`), so checks can reach them on `window`.
- **Checks, not a test suite.** No test runner or check script is added to the repo. Each task writes a Playwright script in `CHECKS` = `/private/tmp/claude-501/s/299763540126/scratchpad/whois-checks/` (Playwright is installed there), runs it against `http://localhost:3737/whois-lookup.html`, and it exits non-zero on any failed assertion. Use `node:assert`. Write the check first and watch it fail before implementing.
- **No network stubbing** (`page.route`) in checks. Real registries for anything reachable on demand. Paths that cannot be produced on demand (rate limiting, an expiring domain) are checked by calling the pure functions with hand-built record objects.
- Be gentle with registries: a check performs each real lookup once and reuses the page.
- Serve with `npx serve . -l 3737` from the repo root (start it if nothing is listening).
- Commit after each task. Subjects are imperative, sentence case, no prefixes, and are published on the colophon page. No `Co-Authored-By` line. Never commit to `main`; the branch is `feature/whois-lookup`.

## Review Focus

1. A pasted URL with a port, path, query or credentials (`https://user@Example.COM:8443/a?b#c`) — expected: looked up as `example.com`. → Task 1 check.
2. An international name (`münchen.de`, `例え.jp`) — expected: converted to its `xn--` form, no crash, a clear "No RDAP server" result where that applies. → Task 1 check.
3. A record missing whole sections (no `events`, no `entities`, no `nameservers`, `vcardArray` absent or malformed) — expected: those rows are left out, nothing throws. → Task 2 check.
4. A user switching or closing tabs while a lookup is still in flight — expected: the late result lands in its own tab (or is dropped if that tab was closed), never in the tab now selected. → Task 3 check.
5. `localStorage` holding junk or the wrong shape under either key — expected: treated as empty, page loads normally. → Task 3 check.

---

### Task 1: Page skeleton and lookup engine

**Files:**
- Create: `whois-lookup.html` (copy of `docs/tool-template.html`, stylesheet path changed to `tools.css`)
- Check: `CHECKS/task1.js`

**Interfaces — Produces:**

```js
cleanInput(raw: string): string | null
// Bare domain, URL or email address -> lowercase ASCII hostname with no trailing dot.
// null when the result is not a valid hostname containing a dot (also null for IP addresses).

loadServers(): Promise<Object<string, string[]>>
// TLD -> server base URLs. Reads SERVERS_KEY ({ fetchedAt, servers }) when younger than
// SERVERS_MAX_AGE_MS, else downloads SERVERS_URL and stores it. Falls back to a stale copy
// when the download fails; rejects when there is no copy at all.

findServer(servers, name: string): { tld: string, url: string } | null
// Longest TLD suffix match. url is the first https: address, always ending in '/'.
// null when there is no entry or no https: address.

failureMessage(status: number, name: string, host: string): string
// The spec's wording for 400 (two-label name), 429 and any other status.

lookupDomain(asked: string): Promise<LookupResult>
// Never rejects.

LookupResult = {
  asked: string,            // the cleaned name the user asked for
  name: string,             // the name the record is for (differs after shortening/renaming)
  state: 'ok' | 'none' | 'error',   // 'none' = no registration found
  message: string | null,   // sentence for 'none' and 'error'
  note: string | null,      // "Showing `x`, the registered domain for `y`" when name !== asked
  registry: object | null,  registryHost: string | null,
  registrar: object | null, registrarHost: string | null,
  registrarNote: string | null     // "The registrar's record could not be loaded"
}
```

Behaviour is the spec's "How a lookup works", steps 1 to 4, including: `404` and `400` both trigger shortening; a shortened name only counts when its record has an event with `eventAction === 'registration'`; a record whose `ldhName` (lowercased, trailing dot removed) differs from the name asked renames the result; the registrar link is the first `links` entry with `rel === 'related'`, an `https:` `href` and a `type` containing `rdap`; requests send `Accept: application/rdap+json` and abort after `REQUEST_TIMEOUT_MS`.

Page for this task: header, lede ("Enter a domain to see who registered it, when, and how it is set up."), a single-line text input `#domain` (placeholder `example.com`, `autocomplete="off"`, `autocapitalize="off"`, `spellcheck="false"`) **above** the `.buttons` row, buttons `#lookup` (primary, "Look up"), `#share`, `#clear`, a results container `#result`, and `#status`. Look up (click or `Enter`) runs `lookupDomain` on the cleaned input and renders into `#result`: the message for `none`/`error`; for `ok`, the note (if any), the registrar note (if any), and the raw records as `<details class="whois-raw">` sections titled "Raw registry record" and "Raw registrar record", each with pretty-printed JSON (`JSON.stringify(x, null, 2)`) in a `<pre>` and a `button.small` Copy. Invalid input shows the error status "Enter a domain such as example.com". While loading, the Look up button is disabled and `#result` says "Looking up `name`…".

- [ ] **Step 1: Write `CHECKS/task1.js`** asserting:
  - `cleanInput`: `'Example.COM.'`→`'example.com'`; `'https://user@Example.COM:8443/a?b#c'`→`'example.com'`; `'me@sub.example.org'`→`'sub.example.org'`; `'  www.bbc.co.uk/news '`→`'www.bbc.co.uk'`; `'münchen.de'`→`'xn--mnchen-3ya.de'`; `'localhost'`, `''`, `'not a domain'`, `'1.2.3.4'`, `'a..b'`, `'-bad-.com'` → `null`.
  - `findServer(await loadServers(), 'google.com')` → `{ tld: 'com', url: 'https://rdap.verisign.com/com/v1/' }`; `'example.de'` → `null`; `'x.kg'` (http-only entry) → `null`. After `loadServers()`, `localStorage[SERVERS_KEY]` parses to an object with a numeric `fetchedAt`.
  - `failureMessage(429, …)` contains "rate limiting"; `failureMessage(503, 'a.com', 'h')` contains "503".
  - Real lookups: `google.com` → `state 'ok'`, `registryHost 'rdap.verisign.com'`, `registrarHost 'rdap.markmonitor.com'`, both records objects. `www.bbc.co.uk` → `ok`, `name 'bbc.co.uk'`, `note` contains both names, `registrar === null`, `registrarNote === null`. `www.wikipedia.org` → `ok`, `name 'wikipedia.org'`. `zzqx-not-real-9931.com` → `none`. `zzqx-not-real-9931.co.uk` → `none`, and `name` is not `'co.uk'`. `example.de` → `error`, message contains "No RDAP server for `.de`".
  - UI: type `google.com`, press Enter → two `details.whois-raw`, the first `<pre>` parses as JSON with `ldhName` matching `/google\.com/i`. Type `nonsense` → `#status` has class `error`.
- [ ] **Step 2: Run it** (`node task1.js`) — expected: fails, page not found.
- [ ] **Step 3: Implement** the page and the functions above.
- [ ] **Step 4: Run it** — expected: exit 0, no console errors on the page (the check fails on any `pageerror`).
- [ ] **Step 5: Commit** `whois-lookup.html` — subject: `Add WHOIS Lookup tool with RDAP lookup and raw records`.

---

### Task 2: Friendly summary

**Files:**
- Modify: `whois-lookup.html`
- Check: `CHECKS/task2.js`

**Interfaces — Consumes:** `LookupResult` (Task 1).

**Interfaces — Produces:**

```js
summarise(result: LookupResult, now?: Date): Summary

Summary = {
  name: string,
  headline: string,                      // "Registered 25 years ago with MarkMonitor Inc. Expires in 3 weeks."
  expiry: 'soon' | 'expired' | null,
  registrar: { name: string, ianaId: string | null } | null,
  registered: Date | null, expires: Date | null, updated: Date | null, refreshed: Date | null,
  statuses: { label: string, codes: string[] }[],    // de-duplicated by label
  nameservers: string[],                 // lowercase, no trailing dot
  dnssec: 'Signed' | 'Not signed' | null,
  contacts: { role: string, redacted: boolean, name, org, email, phone, address }[],  // strings or null
  sources: { host: string, kind: 'registry' | 'registrar' }[]
}

relativeTime(date: Date, now: Date): string    // "25 years ago", "in 3 weeks", "today"
formatDate(date: Date): string                 // "13 Jan 2001", in UTC
summaryText(summary: Summary): string          // plain text for Copy summary
```

Rules beyond the spec's "Single-domain view":
- Merge: dates, statuses, nameservers and DNSSEC come from the registry record, falling back to the registrar record field by field when the registry lacks one. Contacts: for each role, use the registrar record's entity when it is present and not redacted, else the registry's. The registrar is the entity with role `registrar` (registry record first); its `ianaId` is the `publicIds` entry with type `IANA Registrar ID`.
- Entities nest: the abuse contact is usually inside the registrar entity. Walk `entities` recursively.
- Contact roles shown, in this order, with these labels: `registrant` Registrant, `administrative` Administrative, `technical` Technical, `billing` Billing, `abuse` Abuse. A role with no entity in either record is left out.
- vCard reading: `vcardArray[1]` is a list of `[name, params, type, value]`. Use `fn`, `org`, `email`, `tel` (strip a leading `tel:`), `adr` (join the non-empty parts with ", "). Treat anything that is not an array as absent.
- Redacted when: any used value matches `/redacted/i`, or the entity has a remark whose title matches `/redacted/i` and no non-redacted `fn`/`org`/`email`, or no values at all.
- Status labels: `(client|server) transfer prohibited` → "Transfer locked"; `… delete prohibited` → "Delete locked"; `… update prohibited` → "Update locked"; `… renew prohibited` → "Renewal locked"; `… hold` → "On hold (not resolving)"; `active`/`ok` → "Active"; `redemption period` → "Redemption period"; `pending delete` → "Pending deletion"; `pending transfer` → "Pending transfer"; `auto renew period` → "Auto-renew grace period"; `inactive` → "Inactive (no nameservers)". Anything else: shown as it came.
- `expiry`: `'expired'` when `expires < now` or a status is `redemption period` or `pending delete`; `'soon'` when `expires - now <= EXPIRY_WARNING_DAYS` days; else `null`.
- Headline: built from whichever of registered / registrar / expires exist; when expired, the second sentence is "Expired 3 weeks ago."; when nothing exists, "Registered domain."

Rendering: for an `ok` result, a `.card` above the raw sections laid out as in the spec sketch — heading with the name and a `button.small` "Copy summary"; headline with a `.badge.warn` "Expires soon" or `.badge.err` "Expired"; a two-column label/value list (labels are micro labels) for Registrar, Registered, Expires, Updated, Status, Nameservers (one per line, with a `button.small` Copy), DNSSEC; a "Contacts" sub-heading and one row per contact ("Redacted for privacy" when redacted, parts joined with " · " otherwise); a footer line "Sources: `host` (registry) · `host` (registrar)", "Registry data last refreshed `13 Jan 2027, 20:04 UTC`", and a link "DNS records →" to `dns-lookup.html?domain=<name>`. Date values carry the ISO timestamp in `title`; status values carry the original codes in `title`. Rows with no data are left out. A `none` result shows its message plus "This does not guarantee the domain is available." The label/value list stacks to one column at the breakpoint.

- [ ] **Step 1: Write `CHECKS/task2.js`** asserting:
  - With a hand-built result (registry record: events registration `2001-01-13T00:00:00Z`, expiration 10 days after a fixed `now`, statuses `client transfer prohibited` + `server transfer prohibited` + `weird custom`, nameservers `NS1.EXAMPLE.COM.`, `secureDNS.delegationSigned true`, registrar entity with IANA ID `292` and a nested abuse entity with email; registrar record: registrant with `fn: 'REDACTED REGISTRANT'`): `expiry === 'soon'`; `statuses` labels are exactly `['Transfer locked', 'weird custom']` and the first has two codes; `nameservers` is `['ns1.example.com']`; `dnssec === 'Signed'`; `registrar` is `{ name, ianaId: '292' }`; the registrant contact is `redacted`; the abuse contact has the email; `headline` matches `/^Registered \d+ years ago with .+\. Expires in 10 days\.$/`.
  - Expiration one day before `now` → `expiry 'expired'`. A `redemption period` status with a future expiry → `'expired'`.
  - `summarise` of a result whose registry record is `{}` and of one where `entities` is `[{ roles: ['registrant'], vcardArray: 'junk' }]` → no throw; `headline === 'Registered domain.'` for the first.
  - `formatDate(new Date('2001-01-13T23:30:00Z')) === '13 Jan 2001'`; `relativeTime` for +10 days → `'in 10 days'`, −400 days → `'1 year ago'`, same instant → `'today'`.
  - Real `google.com` in the UI: the card shows "MarkMonitor" and "IANA ID 292", a Registered row containing "1997", at least four nameserver lines all lowercase, "Not signed" or "Signed", an Abuse row, a "DNS records →" link whose `href` ends `dns-lookup.html?domain=google.com`, and the raw sections still follow. Clicking "Copy summary" (grant clipboard permission) puts text containing `google.com` and "Registrar" on the clipboard and `#status` reads "Copied to clipboard".
  - Real `zzqx-not-real-9931.com`: the result area contains "This does not guarantee the domain is available."
  - At a 600px viewport the page has no horizontal scrollbar (`document.documentElement.scrollWidth <= innerWidth`).
- [ ] **Step 2: Run it** — expected: fails on `summarise is not defined`.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `task2.js` and `task1.js`** — expected: both exit 0.
- [ ] **Step 5: Commit** — subject: `Show a readable summary above the raw records in WHOIS Lookup`.

---

### Task 3: Tabs, sharing and persistence

**Files:**
- Modify: `whois-lookup.html`
- Check: `CHECKS/task3.js`

**Interfaces — Consumes:** `cleanInput`, `lookupDomain`, the single-domain renderer.

**Interfaces — Produces:**

```js
parseInputList(raw: string): string[]
// Split on whitespace, commas and semicolons; cleanInput each; drop nulls and duplicates.

state = {
  tabs: [{ name: string, status: 'idle' | 'loading' | 'done', result: LookupResult | null }],
  active: string | null,      // name of the selected tab
  view: 'single' | 'compare'  // Task 4 uses 'compare'
}

openDomains(names: string[]): void   // add missing tabs (up to MAX_TABS), select the last, fetch it
selectTab(name: string): void        // select; fetch when status is 'idle'
closeTab(name: string): void
fetchTab(name: string, force?: boolean): Promise<void>   // sets status, stores result, re-renders
buildQuery(): string                 // 'domains=a,b&active=b' (commas not percent-encoded)
readQuery(search: string): { domains: string[], active: string | null, view: 'single' | 'compare' } | null
```

Behaviour is the spec's "Tabs" and "State" sections. Details the spec leaves open:
- The tab row is `<div class="whois-tabs" role="tablist">` between the toolbar and `#result`, hidden when there are no tabs. Each tab is a wrapper holding two buttons: the tab itself (`role="tab"`, `aria-selected`, class `chip`, text = name plus a state marker) and a close button (`aria-label="Close <name>"`, text `×`). State markers, as text after the name: loading `…`, failed `!` (result state `error`), not yet fetched: none, but the pill is styled muted. Left/Right arrow keys move focus between tabs.
- Look up with several names calls `openDomains`. When that would exceed `MAX_TABS`, tabs are added up to the cap and the status (warning) reads "10 domains open — close one to add another"; when already at the cap and the name is new, nothing is added and the same message shows. A name that is already open is selected and re-fetched (`force`).
- When a result renames a tab (`result.name !== tab.name`): if another tab already has that name, the renamed tab is removed and the existing one selected; otherwise the tab takes the new name.
- A result that arrives for a tab that is no longer open is discarded. A result for a tab that is not selected is stored without changing what is on screen.
- After each successful selection the input shows the selected tab's name.
- State is saved to `STORAGE_KEY` as `{ domains, active, view }` on every change to tabs, selection or view.
- `readQuery` returns `null` when there is no `domains` param or no valid name in it. It validates as the spec describes: each name through `cleanInput`, duplicates dropped, cut at `MAX_TABS`, `active` must be in the list else the first, `view` is `'compare'` only when the param is exactly `compare` and there are at least two domains.
- Load precedence: `readQuery(location.search)` (then status "Loaded from URL") → stored state, validated the same way → empty page with `#domain` focused. Loading fetches only the selected tab.
- Share URL: template behaviour with `buildQuery()`; "Nothing to share" when there are no tabs.
- Clear: closes all tabs, empties the input, `#result` and status, removes `STORAGE_KEY` only, resets the URL, shows "Cleared", focuses the input.

- [ ] **Step 1: Write `CHECKS/task3.js`** asserting:
  - `parseInputList('google.com, https://github.com/x\nGOOGLE.com junk')` → `['google.com', 'github.com']`.
  - `readQuery('?domains=a.com,b.org,a.com,bad&active=zzz.com&view=compare')` → domains `['a.com','b.org']`, active `'a.com'`, view `'compare'`; `readQuery('?domains=a.com&view=compare').view === 'single'`; `readQuery('?domains=,,')` and `readQuery('?x=1')` → `null`; twelve names → ten.
  - UI: fresh page has no tabs, `#domain` focused, and no request to any RDAP host was made (collect `page.on('request')`). Enter `google.com` → one tab, selected. Enter `github.com, wikipedia.org` → three tabs, `wikipedia.org` selected and showing its card; `github.com` is `idle` (no request for it yet). Click `google.com` → its card appears with no new registry request (cached). Click `github.com` → it loads.
  - Race: enter `cloudflare.com` and, before it resolves, click the `google.com` tab → after the lookup settles, the card on screen is for `google.com` and the `cloudflare.com` tab is `done`.
  - Enter `www.github.com` → no new tab; `github.com` is selected (rename collides with the open tab).
  - Share: click Share URL → `location.search` is `?domains=google.com,github.com,wikipedia.org,cloudflare.com&active=github.com`, status "URL copied to clipboard", clipboard holds the full URL.
  - Reload without the query → the four tabs come back from storage with `github.com` selected and fetched. Open the shared URL in a new context → same tabs, status "Loaded from URL", only the active domain requested.
  - Close the selected tab → a neighbour is selected. Clear → no tabs, `location.search === ''`, `localStorage[STORAGE_KEY]` is null, `localStorage[SERVERS_KEY]` is still set, status "Cleared".
  - Share URL with no tabs → "Nothing to share".
  - Cap: `openDomains` with twelve made-up `.com` names via the input → ten tabs and the cap message.
  - Junk storage: set `STORAGE_KEY` to `'{oops'`, then to `'{"domains":"x","active":5}'`, and `SERVERS_KEY` to `'[]'`; reload each time → no `pageerror`, empty page; a lookup of `google.com` still works.
  - Keyboard: Tab reaches every tab and close button; each shows a focus ring (`:focus-visible` matches).
- [ ] **Step 2: Run it** — expected: fails on `parseInputList is not defined`.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `task3.js`, `task2.js`, `task1.js`** — expected: all exit 0. (Update the earlier checks only where the page structure they rely on legitimately changed; say so in the report.)
- [ ] **Step 5: Commit** — subject: `Hold several domains as tabs in WHOIS Lookup`.

---

### Task 4: Compare view

**Files:**
- Modify: `whois-lookup.html`
- Check: `CHECKS/task4.js`

**Interfaces — Consumes:** `state`, `fetchTab`, `selectTab`, `summarise`, `formatDate`, `buildQuery`, `readQuery`.

**Interfaces — Produces:**

```js
showCompare(): void          // state.view = 'compare'; fetch idle tabs, at most COMPARE_CONCURRENCY at once
compareRows(tabs): { label: string, cells: string[] }[]   // one cell per tab, '' when unknown
compareText(tabs): string    // tab-separated: header row of names, then one line per row
```

Behaviour is the spec's "Compare view". Details:
- `#compare` is a button at the right end of the tab row, hidden with fewer than two tabs, `aria-pressed="true"` while comparing.
- Rows, in order: Registrar, Registered, Expires, Updated, Status, Nameservers, DNSSEC, Registrant. Dates use `formatDate`; the Expires cell gets the same warn/err badge as the single view. Status and Nameservers cells list one value per line. Registrant is the name or organisation, or "Redacted".
- A column whose tab is loading shows "Loading…" in its first cell; `none` and `error` results show their message in the first cell and leave the rest empty.
- The table is inside `.card` > `.scroll-x`, with a card header holding "Compare" and a `button.small` "Copy table". Column headers are buttons that call `selectTab` (which sets `view` back to `'single'`). Clicking any tab pill does the same. While comparing, no pill has `aria-selected="true"`.
- Closing tabs down to one while comparing returns to the single view of the remaining tab.
- `buildQuery()` in compare view is `domains=a,b&view=compare` (no `active`). Loading a URL or stored state with `view: 'compare'` calls `showCompare()`.
- The first column (row labels) stays readable at 600px; the table scrolls sideways inside `.scroll-x` and the page itself does not.

- [ ] **Step 1: Write `CHECKS/task4.js`** asserting:
  - One tab → `#compare` hidden. Open `google.com, bbc.co.uk, example.de, zzqx-not-real-9931.com` → `#compare` visible; click it → a table with four column headers in tab order; the `google.com` column has a Registered cell containing "1997" and a Registrar cell containing "MarkMonitor"; the `example.de` column contains "No RDAP server"; the unregistered column contains "No registration found"; no pill is selected; `#compare` has `aria-pressed="true"`.
  - Concurrency: instrument with `page.on('request')`/`requestfinished` and assert no more than three registry-or-registrar requests are in flight at once while compare loads (open the page with a fresh six-domain `?domains=…&view=compare` URL).
  - `compareText(state.tabs).split('\n').length === 9` (a header line plus eight rows) and every line has the same number of tab characters. "Copy table" puts that text on the clipboard.
  - Share URL in compare view → `location.search` ends `&view=compare` and has no `active`. Opening that URL in a new context shows the table and status "Loaded from URL".
  - Click the `bbc.co.uk` column header → single view of `bbc.co.uk`, its pill selected, `#compare` `aria-pressed="false"`.
  - Compare again, close tabs until one remains → single view of that tab, `#compare` hidden.
  - At 600px: `document.documentElement.scrollWidth <= innerWidth` while the table's scroll container has `scrollWidth > clientWidth`.
- [ ] **Step 2: Run it** — expected: fails, `#compare` not found.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run all four checks** — expected: all exit 0.
- [ ] **Step 5: Commit** — subject: `Compare open domains side by side in WHOIS Lookup`.

---

### Task 5: Docs, registration and build

**Files:**
- Create: `whois-lookup.docs.md` (headings exactly as `AGENTS.md` lists; the description is one unwrapped line; `## Created` is `2026-12-05 - Initial implementation`)
- Modify: `tools.json` (append the entry from the spec's "Identity" table; `created` and `updated` both `2026-12-05`)
- Regenerate: `index.html`, `colophon.html` via `npm run build`

The docs' Technical Notes must say: lookups go straight from the browser to IANA, the registry and the registrar, and nowhere else; which TLDs are not covered and why; that contact details are usually redacted; that only domain names are stored in the browser; and that record values are rendered as text.

- [ ] **Step 1:** Write the docs and the `tools.json` entry.
- [ ] **Step 2:** Run `npm run build` — expected: exits 0; `index.html` lists "WHOIS Lookup" under Networking; `colophon.html` has a WHOIS Lookup section.
- [ ] **Step 3:** Run all four checks once more — expected: all exit 0.
- [ ] **Step 4:** `git status --short` shows only `whois-lookup.docs.md`, `tools.json`, `index.html`, `colophon.html`. Commit them, then run `npm run build` again; if `colophon.html` changed (it embeds the git log), commit it — subjects: `Register WHOIS Lookup and document it`, `Rebuild colophon`.
