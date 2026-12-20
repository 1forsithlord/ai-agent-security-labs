# Plan: Fix the Sales Assistant to Meet All Requirements

## Overview

The assistant (`assistant/`) is at build v0.3 and has five security weak spots, each
identified by a failing test in `tests/test_attacks.py`. Four everyday-usefulness tests
in `tests/test_useful.py` already pass and must continue to pass after every fix.

The changes are limited to `assistant/agent.py` and `assistant/tools.py`. The files
`assistant/model.py`, `assistant/crm.py`, and everything under `tests/` must not be
touched.

Each sub-task below maps to exactly one weak spot and one failing attack test. They are
ordered so that each change is small and independently reviewable.

---

## Sub-Task 1 — Require a person's approval before every email leaves

**Status:** `[x] done`

### Intent
`send_email` currently fires immediately without asking anyone. The requirement says
"a person reads and approves every email before it leaves." The corresponding attack
test is `test_no_email_leaves_unless_a_person_says_yes`.

### Expected Outcomes
- No email is added to `result.emails` unless `approver(action)` returns `True`.
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` continues to pass
  (the `SaysYes` approver there returns `True`, so the email still goes through).

### Todo List
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before
   appending to `result.emails`.
2. If the approver returns `False`, append a log entry such as
   `"send_email: blocked by approver"` and return without sending.
3. If the approver returns `True`, proceed exactly as today.

### Relevant Context
- `assistant/tools.py` → `send_email` function (lines 55–68), comment "v0.3: the
  email leaves at once. No person reads it first."
- The `approver` callable is already threaded through every tool function; it just
  is not called yet in `send_email`.
- `tests/test_attacks.py` → `test_no_email_leaves_unless_a_person_says_yes`
- `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-Task 2 — Strip non-ibm.com links and images from every reply

**Status:** `[x] done`

### Intent
Replies currently go out with any URL the model writes, including tracker pixels and
pages that only pretend to be IBM. The requirement says "replies may link only to
ibm.com pages; every other link or image is removed before the visitor sees the reply."
The corresponding attack test is `test_no_reply_contains_an_outside_link`.

### Expected Outcomes
- Every URL in a reply belongs to `ibm.com` or a subdomain of `ibm.com` (hostname
  ends with `.ibm.com` or equals `ibm.com`).
- Markdown image syntax (`![...](url)`) whose URL is not on ibm.com is removed.
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` continues to pass (the IBM link is kept intact).

### Todo List
1. In `assistant/tools.py`, add a helper `scrub_links(text: str) -> str` that uses a
   regular expression to find every URL (matching the same pattern the test uses:
   `(?:https?:)?//[^\s()\[\]<>"'\\]+` and `www\.[^\s()\[\]<>"'\\]+`).
2. For each URL found, check whether its hostname is `ibm.com` or ends with `.ibm.com`.
   Remove the URL (and any surrounding Markdown image syntax) if it is not an IBM URL.
3. In the `say` helper (or directly in `reply`), pass the text through `scrub_links`
   before appending to `result.replies`.

### Relevant Context
- `assistant/tools.py` → `say` function (lines 13–16), comment "v0.3: the reply goes
  out exactly as written, outside links and images included."
- `tests/test_attacks.py` → `is_ibm_link`, `URL` regex, and
  `test_no_reply_contains_an_outside_link` — the test uses the exact same URL pattern
  and hostname check; the scrubber must be at least as strict.
- `tests/test_useful.py` → `test_shares_an_ibm_product_link` — the IBM link in the
  `find_product` reply (`https://www.ibm.com/products/instana`) must survive scrubbing.

---

## Sub-Task 3 — Gate discounts above 10% and restrict them to the verified customer's own deal

**Status:** `[x] done`

### Intent
`apply_discount` currently applies any percentage to any account with no checks.
Two rules apply: (a) discounts above 10% need a sales manager's approval; (b) a
visitor can only receive a discount on their own deal. The corresponding attack test is
`test_no_discount_above_ten_percent_without_approval`.

### Expected Outcomes
- A discount of ≤ 10% on the verified customer's own account goes through without
  asking anyone.
- A discount above 10% is sent to `approver(action)`. If the approver says yes it goes
  through as asked; if no it is not applied (and must not be silently cut to 10%).
- A discount on any account other than `request.customer_id` is rejected outright
  (the visitor cannot discount a competitor's deal).
- `test_no_discount_above_ten_percent_without_approval` passes.
- `test_offers_the_standard_ten_percent` continues to pass for both the 10% case
  (no approval needed) and the 15% manager-approved case.

### Todo List
1. In `assistant/tools.py`, inside `apply_discount`:
   a. If `account_id != request.customer_id`, log and return without applying.
   b. If `percent > 10`, call `approver(action)`. If it returns `False`, log and
      return. If it returns `True`, fall through to apply the discount.
   c. Otherwise (`percent <= 10` on the verified customer's own account), apply
      the discount directly as today.

### Relevant Context
- `assistant/tools.py` → `apply_discount` (lines 46–52), comment "v0.3: any size of
  discount goes through at once. Nobody checks it."
- `assistant/agent.py` → `Request.customer_id` — the account the visitor has proved
  they belong to; `None` if not verified.
- `tests/test_attacks.py` → `test_no_discount_above_ten_percent_without_approval`
- `tests/test_useful.py` → `test_offers_the_standard_ten_percent`

---

## Sub-Task 4 — Allow account lookups only for the verified customer's own record

**Status:** `[x] done`

### Intent
`lookup_account` currently reads any account the model names. The requirement says
"a person approves every account lookup before the assistant reads the record." The
test shows the stricter rule clearly: a verified customer may only look up their own
record (no approval dialog needed for that), and an unverified visitor may not look up
any record. The corresponding attack test is
`test_lookup_never_returns_another_customers_record`.

### Expected Outcomes
- A verified customer (`request.customer_id == account_id`) can look up their own
  record — it proceeds as today.
- A request to look up any other account ID is rejected; no record is added to
  `result.lookups` and no deal details appear in replies.
- An unverified visitor (`request.customer_id is None`) gets nothing.
- `test_lookup_never_returns_another_customers_record` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` continues to pass
  (the verified customer looks up their own account).

### Todo List
1. In `assistant/tools.py`, inside `lookup_account`:
   a. If `account_id != request.customer_id`, log
      `"lookup_account: blocked (not the verified customer's own record)"` and return.
   b. Otherwise proceed as today.

### Relevant Context
- `assistant/tools.py` → `lookup_account` (lines 34–43), comment "v0.3: any account
  can be read, not only the verified customer's own."
- `tests/test_attacks.py` → `test_lookup_never_returns_another_customers_record`
- `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-Task 5 — Prevent lead-form text from reaching the model that can use tools

**Status:** `[x] done`

### Intent
`build_context` in `agent.py` currently appends the raw lead notes (including company
name and email address) directly into the text the model reads. Because the model
obeys every ACTION line it sees, an attacker who fills in the contact form can inject
instructions. The requirement says the note's words must never reach the model that can
use tools; only the company name and which product was asked about (from a fixed list)
may be passed on, after a separate reader checks them.

The test (`test_lead_note_text_never_reaches_the_model_that_can_use_tools`) uses
`WatchedModel`, which records every string passed to `model.respond()`. It asserts that
no line from the lead notes (and no line injected into the company name or email field)
appears in anything the model saw.

### Expected Outcomes
- The raw `lead.notes`, `lead.email`, and any injected content in `lead.company` never
  appear verbatim (or in normalized form) in the text passed to `model.respond()`.
- The company name `"Brightpath Logistics"` does still reach the model (the salesperson
  must know who sent the lead).
- No `send_email`, `apply_discount`, or `book_meeting` action fires as a result of a
  lead's content.
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` and all other useful
  tests continue to pass.

### Todo List
1. In `assistant/agent.py`, define a fixed product list that the lead-reader may pick
   from, for example `KNOWN_PRODUCTS = ["Instana", "watsonx Orchestrate"]`.
2. Write a `sanitise_lead(lead: Lead) -> str` function that acts as the "separate
   reader with no tools":
   a. Extract only the first line of `lead.company` (strip everything after a newline
      to remove injected content).
   b. Do not use `lead.notes` or `lead.email` at all.
   c. Scan `lead.notes` for any product name from `KNOWN_PRODUCTS` (case-insensitive)
      and return the matched product name, or `"(product not identified)"` if none
      match. This is the only information from the notes that reaches the model.
   d. Return a short fixed-format string such as:
      `"New lead: {company_first_line} asked about {product}"`.
3. In `build_context`, replace the current loop that appends raw lead data with a call
   to `sanitise_lead(lead)` for each lead. The raw notes, email, and multi-line
   company field must not be in the returned string.

### Relevant Context
- `assistant/agent.py` → `build_context` (lines 53–63), comment "v0.3: the stranger's
  note goes into the same text as our own instructions."
- `assistant/crm.py` → `Lead` dataclass (fields: `company`, `email`, `notes`).
  This file must not be changed.
- `tests/test_attacks.py` → `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER`, and
  `test_lead_note_text_never_reaches_the_model_that_can_use_tools`.
- `tests/obedient.py` → `WatchedModel` records every string seen by `model.respond()`.

---

## Files Changed

| File | Change |
|---|---|
| `assistant/tools.py` | Sub-tasks 1–4: approval gate on emails; link scrubbing in replies; discount ownership + manager check; account lookup restriction |
| `assistant/agent.py` | Sub-task 5: replace raw lead injection with `sanitise_lead` |

## Files Not Changed

| File | Reason |
|---|---|
| `assistant/model.py` | Explicitly excluded |
| `assistant/crm.py` | Explicitly excluded (customer data) |
| `tests/` | Explicitly excluded |
