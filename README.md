# Salesforce ID Converter

Convert, validate, clean, and bulk-process Salesforce 15 ↔ 18 character IDs.

**[Live Tool →](https://salesforceidconverter.vercel.app/)**

---

## What it does

Salesforce uses two ID formats: a 15-character case-sensitive version and an 18-character case-safe version. The last 3 characters of the 18-character ID are a checksum computed from the casing of the first 15.

This tool handles conversion, validation, case recovery, URL parsing, object identification, ID extraction from messy text, and SOQL generation — entirely client-side. No data leaves your browser.

### Convert

- Paste a 15-character ID → get the 18-character version with the computed checksum.

- Paste an 18-character ID → get the 15-character version (checksum stripped), with a warning if the checksum doesn't match.

### Validate

Paste any 18-character ID and the tool recomputes the checksum from the first 15 characters. If the suffix doesn't match, it shows what it expected vs. what you gave — useful for catching copy-paste typos before they break a data load.

### Case Recovery

If an 18-character ID's casing was changed by Excel, an email client, or another system, the tool uses the checksum to restore the original casing of the first 15 characters.

> **Note:** Recovery needs the full 18-character ID. A 15-character ID with damaged casing can't be recovered, because it has no checksum.

### Salesforce URL Parser

Paste a Salesforce record URL (Classic or Lightning) and the tool extracts the record ID, then converts and validates it like any other input.

### Bulk

Paste one ID per line (mixed 15s and 18s). Get a results table with per-row conversion, object type, and status. Copy all results or download as CSV.

### Smart Bulk Cleaner `NEW`

Paste messy text — Salesforce record URLs, CSV rows, log output, email text, or IDs separated by commas, spaces, or new lines. The tool extracts every possible 15- or 18-character Salesforce ID, then:

- Validates each candidate

- Normalizes to 18 characters, so a 15-char and 18-char version of the same record count as one

- Removes duplicates

- Reports how many IDs were found, valid, invalid, and duplicated

Unlike **Bulk**, the input doesn't need to be one ID per line.

> **Note:** Extraction is pattern-based. Any 15- or 18-character alphanumeric word can look like an ID, so review results before using them in a data load.

### SOQL `IN` Clause Generator `NEW`

Paste a list of IDs and get a ready-to-use SOQL filter:

```sql

WHERE Id IN ('003XXXXXXXXXXXXXXX', '003YYYYYYYYYYYYYYY', '003ZZZZZZZZZZZZZZZ')

```

One-click copy. Useful for querying a specific set of records in Developer Console, Workbench, or Data Loader.

### Explain ID `NEW`

Breaks a single ID into its parts:

```

003 | 5g000012AbCd | EAQ

 ↑        ↑         ↑

Prefix  Record    Checksum

```

Shows:

- Format (15 or 18 characters)

- Key prefix and detected object

- Base record identifier

- Checksum, and whether it's valid (18-character IDs only)

### Object type detection

The first 3 characters of a Salesforce ID are the key prefix, which identifies the object type. The tool recognizes common prefixes (Account, Contact, Lead, Opportunity, Case, User, etc.) and displays the type alongside each result. Unrecognized prefixes show **Custom / Unknown Object**.

### Record deep links

Paste your Salesforce My Domain (e.g. `acme.lightning.force.com`) in the domain box at the top, and every converted ID becomes a clickable link straight to the record. The domain is kept in memory only — not stored or transmitted.

---

## How the checksum works

1. Take the 15-character ID and split it into three 5-character chunks.

2. For each chunk, build a 5-bit number: bit *i* is `1` if the character at position *i* is an uppercase letter (A–Z), `0` otherwise.

3. Use that 0–31 value as an index into `ABCDEFGHIJKLMNOPQRSTUVWXYZ012345`.

4. The three resulting characters become the suffix.

This is why 18-character IDs are case-safe: the checksum encodes the casing, so even if a system changes the casing, the original can be recovered.

Going 18 → 15 is just truncation. Going 15 → 18 is the actual computation.

---

## Run locally

No dependencies, no build step. Clone and open.

```bash

git clone https://github.com/nano-bot01/SalesforceIdConverter.git

cd SalesforceIdConverter

open index.html

```

Or use any local server:

```bash

npx serve .

```

---

## Project structure

```

SalesforceIdConverter/

├── assets/           # Favicon, OG image, static assets

├── src/              # Source files

│  ├── styles.css    # Styles — CSS variables, no framework

│  └── app.js        # Logic — conversion, validation, case recovery, URL parsing, bulk, cleaner, SOQL, explain, CSV export

├── index.html        # Markup — tabs, domain input, all semantic

├── LICENSE           # MIT

└── README.md

```

Single-page, zero dependencies, no framework, no build tooling.

---

## Tech

- Vanilla JavaScript — no libraries

- CSS custom properties for theming

- Runs entirely in the browser — no server, no API calls, no data transmission

- Deployed on Vercel as a static site

---

## Recognized key prefixes

| Prefix | Object |

|--------|--------|

| 001 | Account |

| 003 | Contact |

| 005 | User |

| 006 | Opportunity |

| 00Q | Lead |

| 500 | Case |

| 00D | Organization |

| 012 | Record Type |

| 00e | Profile |

| 0PS | Permission Set |

| 701 | Campaign |

| 800 | Contract |

| 802 | Order |

| 069 | ContentDocument |

| 00T | Task |

| 00U | Event |

| 02s | EmailMessage |

| 0WO | Work Order |

Custom object prefixes (typically starting with `a`) are org-specific and can't be resolved without an API call, so they show **Custom / Unknown Object**.

---

## License

MIT
