# Business data

Same keys, wallet, webhooks and test mode as registrations; those are in the skill's main file.
Base URL `https://api.fastcac.com/v1`; send `Authorization: Bearer $FASTCAC_KEY` and an
`Idempotency-Key` on every `POST` (a retry with the same key gets the first answer and isn't
charged again).

Never write prices into code or copy. They're at https://fastcac.com/api/pricing; each charged
response carries `amount_charged` and `transaction_id`.

## Pick the call

| Need | Call | Charged? |
|---|---|---|
| Find businesses by name or number | `GET /v1/businesses/search?query=` | Yes, whenever CAC answers (empty results too) |
| One business's full record with officers and shareholders | `POST /v1/businesses/lookups` | Yes |
| Check what an applicant told you (number, name, active?) | `POST /v1/businesses/verifications` | Yes, whenever CAC answers (`not_found` too) |
| …and whether named people are its officers | same, with `officers` | Yes, a higher price (one charge in total) |
| Get told when a business's status or name changes | `POST /v1/businesses/monitors` | Yes, per 30 days |
| A person's NIMC record from their NIN | `POST /v1/identities/nin_lookups` | Yes |
| Which years of Annual Returns a business still has to file, with prices | `GET /v1/annual-returns?number=` | Yes, whenever CAC answers |
| Annual returns prices once read (after a check) | `GET /v1/annual-returns/prices?number=` | No |
| File a company's Annual Returns for years due | `POST /v1/annual-returns/filings` | Yes, per year, right before it's filed |
| Follow, retry or cancel a filing; the acknowledgement letter | `GET /v1/annual-returns/filings/{id}`, `POST …/retries`, `POST …/cancellations`, `GET …/years/{year}/acknowledgement` | Retries charge afresh; the rest are free |

Reading a lookup, verification or NIN lookup again by id (`GET …/{id}`) is free. Only your
organization, in the same mode, can read them.

## Registration numbers

A number can be digits only (`7654321`) or carry its register prefix (`RC 7654321`, `BN-1234567`).
Registers (`type`): `BN` business name, `RC` company, `IT` incorporated trustees, `LP` limited
partnership, `LLP` limited liability partnership. The same digits can exist in more than one
register: send the prefix or `type`, or you get `400 type_required` with the options in `details.types`.

## Search CAC's register (charged)

```bash
curl "https://api.fastcac.com/v1/businesses/search?query=Ada%20Foods" -H "Authorization: Bearer $FASTCAC_KEY"
```

- Up to 50 `cac_record`s, best match first: `number`, `type`, `type_label`, `name`, `status`
  (`ACTIVE`, `INACTIVE`, `STRUCK OFF`…), `active`, `registered_on`; plus `amount_charged` and
  `transaction_id` on the list.
- Charged (`business_search_charge`) whenever CAC answers, even with no matches. Not charged on
  `503 cac_search_unavailable`, `400` or `429`. A wallet that can't cover it gets
  `402 insufficient_balance` before anything is searched.
- `Idempotency-Key` only covers `POST`s, so a retried search is charged again; keep results you need.
- Test keys search the **real** register too, charged to the test wallet.
- 30 a minute per organization live, 10 test (live lookups, verifications and new monitors count too).
- `query` under 2 characters: `400 parameter_invalid`. `503 cac_search_unavailable`: retry in a minute.

## Look up a business (charged)

```bash
curl https://api.fastcac.com/v1/businesses/lookups -H "Authorization: Bearer $FASTCAC_KEY" \
  -H "Idempotency-Key: $(uuidgen)" -H "Content-Type: application/json" -d '{"number": "RC 7654321"}'
```

Returns a `cac_lookup` (`cacl_…`): `name`, `status` (always read fresh), `active`, `registered_on`,
`address`, `email`, and `officers`:

- Everyone who runs or owns it, **once each with every role**: `roles` from `proprietor`, `partner`,
  `trustee`, `director`, `secretary`, `shareholder`, `psc`; `role` is the first of them.
- Per officer: `corporate`, `status`, `appointed_on`, `gender`, `date_of_birth`, `nationality`,
  `occupation`, `phone`, `email`, `address` (null when hidden at CAC), `shares` (`count`, `type`,
  `percent`), `psc` (control details; often null).
- Never returns government ID numbers, or people who only filed paperwork.
- `source` and `fetched_at`: every lookup reads the record fresh from CAC's records (`source: "fresh"`).
  For a business this organization already looked up (a paid verification doesn't count),
  `?cache=true` returns our copy free (`source: "cache"`, `amount_charged: "0.00"`, its `fetched_at`);
  name and status are still read on the call. With no copy it's fresh and charged, so check `source`.
  Use it to show officers again; leave it off when you need the record as CAC has it today. It's per
  mode: a test lookup doesn't make a live one free.
  An erased lookup doesn't count.

| Outcome | Charged |
|---|---|
| The record | Yes (`cac_lookup_charge`) |
| The record from our copy (`cache=true`, a business already looked up) | No |
| `404 cac_record_missing` | No |
| `503 lookup_unavailable` | Charged then refunded (`cac_lookup_refund`) |
| `402 insufficient_balance` (live: checked before the number is searched, so it comes first; skipped with `cache=true` for a business already looked up) | No |
| `503 cac_search_unavailable`, `400` | No |

Live: 60 a minute per organization.

## Verify a business

```bash
curl https://api.fastcac.com/v1/businesses/verifications -H "Authorization: Bearer $FASTCAC_KEY" \
  -H "Idempotency-Key: $(uuidgen)" -H "Content-Type: application/json" \
  -d '{"number": "RC 7654321", "name": "Ada Foods Ltd", "officers": ["Ada Obi"]}'
```

`officers` is optional, up to 10 names, each at least two words. Response (`bver_…`):

| `result` | When |
|---|---|
| `match` | Name exact, business active, every officer sent matched. |
| `partial` | Name close but not exact, or not active, or an officer didn't match. |
| `no_match` | The name is a different business's. |
| `not_found` | CAC has no business with that number. |

`result` is a summary; apply your own rules to `checks`: `number_found`; `name.result`
(`exact` / `close` / `no_match`), `name.score` (0-1), `name.registered_name`; `active`, `status`;
`officers` (one per name sent: `matched`, and when matched `roles`, `role`, `officer` with the same
details as a lookup; `null` when none sent). Officer names match word for word in any order when
every word of the shorter is in the longer ("Ada Obi" ↔ ADA CHIOMA OBI); initials and common spelling
variants count, misspellings don't. Only the result and checks are stored, not the other officers;
use a lookup for everyone. With officers, `source`/`fetched_at` say whether they were checked against
a fresh record or (with `?cache=true`, for a business already looked up, free) our copy; both are null
without officers.

| Outcome | Without officers | With officers |
|---|---|---|
| A result | Charged (`business_verification_charge`) | Charged at the officers price (`business_verification_charge`), one charge in total; free with `cache=true` for a business already looked up |
| `not_found` | Charged | Charged at the price without officers (officers aren't checked) |
| `503 lookup_unavailable` | n/a | Charged then refunded (`business_verification_refund`) |
| `503 cac_search_unavailable`, `402`, `400` | Not charged | Not charged |

Live: 60 a minute per organization. A `not_found` applicant can register a business name through
the API (see [Registering a business name](registrations.md)).

## Monitor a business (charged per 30 days)

```bash
curl https://api.fastcac.com/v1/businesses/monitors -H "Authorization: Bearer $FASTCAC_KEY" \
  -H "Idempotency-Key: $(uuidgen)" -H "Content-Type: application/json" \
  -d '{"number": "RC 7654321", "external_id": "merchant-4471"}'
```

- Returns a `business_monitor` (`mon_…`): `number`, `type`, `type_label`, `name`, `status`, `active`, `external_id`, `state`
  (`active`, `paused`, `deleted`), `paid_through`, `last_checked_at`, `last_changed_at`, `amount_charged`.
- CAC's register is read once a day. Charged on adding and again each time `paid_through` passes
  (`business_monitor_charge`).
- `409 monitor_exists` (the existing id in `details.monitor`), `404 cac_record_missing`,
  `400 type_required`, `402 insufficient_balance`, `503 cac_search_unavailable`: none charged.
- `GET /v1/businesses/monitors` (filter `external_id`, page `starting_after`, `include_deleted=true`),
  `GET …/{id}`, `DELETE …/{id}` stops it at once (the rest of the 30 days isn't refunded).
- A renewal the wallet can't cover pauses it (`monitor.paused`, once; no checks). After funding, the
  next daily check charges, starts a fresh 30 days and sends `monitor.resumed`.

Webhooks (subscribe an endpoint to them), each carrying the monitor with your `external_id`:
`business.status_changed` (`status`, `previous_status`; usually `ACTIVE` → `INACTIVE` for unfiled
annual returns), `business.name_changed` (`name`, `previous_name`), `monitor.paused`, `monitor.resumed`.
If CAC is down or briefly loses a record, nothing changes and no event is sent.

## Annual returns

Every annual returns call is under `/v1/annual-returns`. The number can be a business name's, company's or
trustees' (`BN…`, `RC…`, `IT…` or bare digits); we work out the register.

### Years due (charged)

`GET /v1/annual-returns?number=RC%207654321` (`type` only for `400 type_required`; `LP`/`LLP` are
`400 type_unsupported`) is read live from CAC's portal, usually in a few seconds. It returns `name`,
`status`/`active`, `registered_on`, `years_due` (oldest first), `years_due_count`, `can_file`, `years_filed`
with `last_year_filed`, `years_pending` (awaiting CAC's approval), and for companies and trustees
`years_started` and `years_queried`. `checked_at` says when CAC was asked; an answer is kept for an hour
(`source: cache`) unless you send `fresh=true`. Charged whenever CAC answers, kept answers included
(`annual_returns_charge`); not charged: `404 cac_record_missing`, `503 annual_returns_unavailable`, `402`,
`400`. Live: 30 checks a minute (bare digits also use the search limit).

`prices` (null when nothing is due): `{status, currency: "NGN", exact, years: [{year, amount, exact}], total,
quoted_at, retry_after_seconds}`, whole naira. Each year is CAC's live amount (fee and any late penalty)
plus our charge, as one figure; the first year in a filing costs more than each extra year. CAC is asked a
few seconds a year, so the first check often has `status: "checking"`: poll
`GET /v1/annual-returns/prices?number=` (free for an hour after a charged check of that business with the
same key mode, else `404 annual_returns_not_checked`) until `done`. `exact: false` is an estimate from CAC's
lowest fee. Prices are subject to change: filing reads CAC's amount again and charges exactly that.

### File them (companies only for now)

`POST /v1/annual-returns/filings` with an `Idempotency-Key`:

```json
{"number": "RC 7654321", "years": [2024, 2025],
 "authorised": {"name": "Ada Obi", "designation": "Director"},
 "figures": {
   "2024": {"turnover": "2500000", "net_assets": "800000", "company_type": "small", "agm_date": "2025-06-30",
            "financial_statement": {"file_name": "statement-2024.pdf", "content_base64": "<base64 PDF>"}},
   "2025": {"turnover": "2500000", "net_assets": "800000"}},
 "external_id": "ar-order-77"}
```

- `years`: 1-20, each in `years_due`, filed oldest first. `figures` needs one entry per year:
  `turnover` and `net_assets` (whole naira as strings) are required; optional `company_type` (`small`,
  `private`, `guarantee`, `big`), `agm_date` (`YYYY-MM-DD`), `class_of_shares`, `indebtedness`,
  `max_amount`, `financial_statement` and up to 5 `other_documents` (`{file_name, content_base64}`, PDF,
  at most 5 MB each). `max_amount` on the filing caps the whole filing.
- Many years in one request are filed oldest first, one at a time (first-year price, then each extra year
  cheaper). Or send one year per request: each is priced as a first year, and a filing for another year of
  the same business is accepted and queues behind the earlier one.
- `on_failure` (optional): `stop` (default) means the years after a failed year don't start and aren't
  charged; they show `status: waiting` with `waiting_on: <failed year>`, and a retry files the failed year
  then carries on with them in order. `continue` means the other years go ahead and the failed year is
  retried on its own (but `insufficient_balance` and `cac_busy` fail the later years too). While years wait,
  the filing's `status` is `failed` or `partly_failed`.
- Answers `202` with an `annual_return_filing` (`arf_…`) in `processing`, each year `queued`. Years are
  filed in the background, a few minutes each.
- Money: the wallet must cover the expected prices at POST (`402 insufficient_balance` with
  `details.amount_needed`; nothing charged). Right before each year is filed, CAC's amount is read again and
  exactly that plus our charge is taken (`amount_charged` per year, `annual_returns_filing_charge`). A year
  that fails before CAC is paid isn't charged, or is refunded in full (`refunded: true`,
  `annual_returns_filing_refund`). After CAC is paid there's no refund, even on a query or rejection.
  The filing's `amount_charged` is charges less refunds, retries included.
- POST errors (none charged): `400 parameter_invalid` (`param` such as `figures.2024.agm_date`),
  `400 file_type_unsupported` / `file_too_large` / `file_empty` (a document that isn't a PDF, is over 5 MB,
  or is empty; `param` names it), `400 type_unsupported` (`LP`/`LLP`), `400 type_required`,
  `404 cac_record_missing`, `409 filing_in_progress` (a year is already in a filing still being filed or
  waiting in one; other years of the business queue instead; `details.filing_id` when it's yours),
  `422 year_not_due` (`details.years_due`), `422 type_unsupported` (business names and trustees, coming),
  `503 filing_unavailable` (live filing not open yet; test keys work), `503 annual_returns_unavailable`.
  Live key with bare digits: the register is found with CAC's search first, so also `429 rate_limited` and
  `503 cac_search_unavailable`; send the prefix to skip it. Unknown filing id: `404 resource_missing`.

### Follow it

`GET /v1/annual-returns/filings/{id}` (and `GET /v1/annual-returns/filings` with `status`, `number`,
`external_id`, `limit`, `starting_after`). Filing `status`: `processing` (a year is queued or being filed),
`submitted` (every year reached CAC), `partly_failed` (some reached CAC, and the rest failed, were cancelled,
or are waiting), `failed` (none reached CAC), `cancelled` (every year cancelled, none reached CAC). Each of `years[]` has `status`:

| Year `status` | Meaning |
|---|---|
| `queued`, `filing` | Waiting its turn, or on CAC's portal now. |
| `waiting` | `on_failure: stop` and an earlier year failed (`waiting_on`). Not charged. A retry files it (after the failed year, if that can be retried), or cancel. |
| `paid_not_submitted` | CAC was paid; FastCAC is finishing it with CAC. No action. |
| `submitted` | With a CAC officer. Checked every 30 minutes. |
| `queried` | CAC asked for something (`query_reason`). FastCAC's team answers it for now. |
| `approved` | Done. `acknowledgement_available: true`. |
| `rejected` | CAC refused it (`query_reason`). No refund. File the year again with a new filing. |
| `failed` | Not filed; not charged or refunded. Read `failure_code` and `retryable`. |
| `cancelled` | Stopped at your request before CAC was paid. |

Also per year: `attempts`, `waiting_on`, `amount_charged`, `transaction_id`, `refunded`, `refund_transaction_id`,
`price_now`, `rrr`, `cac_reference`, `documents[{kind, file_name, uploaded}]`, the `…_at` times,
`failure_message`.

### When a year fails

| `failure_code` | Money | Way out |
|---|---|---|
| `insufficient_balance` | not charged | fund, then retry |
| `price_above_max` (`price_now` has the price) | not charged | retry with a higher `max_amount` |
| `draft_in_progress` (someone else's return is open on CAC's portal) | not charged | retry later |
| `cac_busy` | not charged | retry |
| `cac_unavailable` (CAC's portal down about 30 minutes) | refunded | retry |
| `payment_unavailable`, `payment_failed` (before money left) | refunded | retry |
| `year_not_due` (filed elsewhere meanwhile) | not charged | nothing for that year; not retryable (years waiting behind it can still be retried) |

- `POST /v1/annual-returns/filings/{id}/retries` `{years?, max_amount?, figures?}` files the
  `retryable: true` years again on the same filing, and the `waiting` years. Default: every retryable and
  waiting year, including years waiting behind a year that can't be retried (such as `year_not_due`).
  `years` may name retryable or waiting years; years waiting on a named year go with it, after it. A
  waiting year whose failed year can be retried must be sent with it, else `422 year_not_retryable` with
  `details.waiting_on`. Each is a
  new attempt, charged afresh at the live price. `max_amount: null` removes the cap; `figures` replaces a year's figures (and,
  when sent, its documents). `202`; `409 filing_in_progress` while it's still processing;
  `422 nothing_to_retry` / `year_not_retryable` (`details.retryable_years`). Unknown filing, or a year not
  in the filing on the acknowledgement route: `404 resource_missing`.
- `POST /v1/annual-returns/filings/{id}/cancellations` (no body) cancels every year CAC isn't being paid
  for yet (`queued` and `waiting` included) and refunds any charge for them; years being paid carry on. `409 nothing_to_cancel`.
- `GET /v1/annual-returns/filings/{id}/years/{year}/acknowledgement` returns CAC's acknowledgement letter
  (PDF) once the year is `approved`; before that, or when CAC's portal hasn't given it yet,
  `404 document_not_available`.

Webhooks, one per year (`data`: `id` (`arf_…`), `external_id`, `year`, `status`, `previous_status`, and
`failure_code` on failed): `annual_return.filed`, `annual_return.failed`, `annual_return.queried`,
`annual_return.approved`, `annual_return.rejected`, `annual_return.cancelled`. A `waiting` year gets none until
it's filed, fails or is cancelled. Missed one? GET the filing.

## NIN lookup (charged)

`POST /v1/identities/nin_lookups {"nin": "<11 digits>", "consent": true}` returns NIMC's record:
names, `gender`, `date_of_birth`, `phone`, `address`, `photo` (JPEG `data:` URI), `nimc_data`.
`consent: true` confirms the person agreed (else `400 consent_required`). Not charged or refunded
(`nin_lookup_refund`): `422 nin_not_found`, `503 nin_lookup_unavailable`, `402`, `400`. Live: 60 a
minute. Use it in a registration via the proprietor's `nin_lookup` (see [Registering a business name](registrations.md)).

## Erase personal data (free)

- `DELETE /v1/businesses/lookups/{id}`, `DELETE /v1/businesses/verifications/{id}`,
  `DELETE /v1/identities/nin_lookups/{id}`, with a key in the same mode. Free and idempotent.
- Returns the object with `erased_at` set and its personal fields `null` (a lookup's `officers` is `[]`,
  a verification's `checks` is `null`); `GET` returns the same afterwards. The id, number, register,
  a verification's `result`, time and charge stay.
- An erased NIN lookup can't fill in a new proprietor or supply the passport (`400 parameter_invalid`);
  proprietors it already filled keep their details.
- Owners and admins can set automatic erasure after 30, 90 or 365 days in the dashboard (Organization
  settings → Data retention); the default keeps results.

## Test mode

Test keys never reach CAC or NIMC (search is the exception: it uses the real register, charged to
the test wallet).

- Lookups, verifications and monitors use one test business: ADA FOODS VENTURES when `type` is `BN`,
  ADA FOODS LIMITED otherwise, active, with ADA CHIOMA OBI as proprietor/director (in the LIMITED she's
  director, shareholder and psc; EMEKA JOHN OBI holds the other 25%). So
  `{"number": "RC 7654321", "name": "Ada Foods Ltd", "officers": ["Ada Obi"]}` is a `match`.
- `simulate` (query parameter):
  - search: `cac_search_unavailable`, `insufficient_balance`
  - lookups: `cac_record_missing`, `lookup_unavailable`, `insufficient_balance`
  - verifications: `not_found`, `inactive`, `cac_search_unavailable`, `insufficient_balance`; with
    officers also `lookup_unavailable`
  - monitors: `cac_record_missing`, `insufficient_balance`
  - annual returns checks: `cac_record_missing`, `annual_returns_unavailable`, `insufficient_balance`
    (every number is ADA FOODS VENTURES (BN), ADA FOODS LIMITED (RC, and bare digits) or ADA FOODS
    FOUNDATION (IT); made-up prices, always `done`)
  - annual returns filings and retries: `approved`, `queried`, `rejected`, `paid_not_submitted` (then
    `submitted` a minute later) or `failed:<code>` (any failure code; plain `failed` is `cac_unavailable`).
    Without it each year goes to `submitted`. Test filings use ADA FOODS LIMITED (2024-2026 due), charge
    the test wallet a made-up price, follow the live money rules and send the same webhooks; the
    acknowledgement letter is a made-up PDF.
  - NIN lookups: `nin_not_found`, `insufficient_balance` (otherwise always the test person ADA CHIOMA OBI)
- Test monitors are never read from CAC or renewed. Trigger a change and its events with
  `POST /v1/test_helpers/businesses/monitors/{id}/changes {"status": "INACTIVE"}` (and/or `name`;
  same value sends nothing; `409 monitor_deleted` on a stopped monitor; `403 test_mode_only` live).
- Charged calls spend the test wallet.

Docs: https://docs.fastcac.com/guides/business-lookups · /guides/business-verifications ·
/guides/business-monitors · /guides/annual-returns · /guides/annual-returns-filing · /guides/nin-lookups ·
/test-mode
