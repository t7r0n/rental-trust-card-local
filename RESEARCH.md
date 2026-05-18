# Research And Plan Review

Company: Zumper
Project: `trust-cardamom`

## Refined Thesis

Rental marketplaces need visible trust artifacts that catch scam listings without over-blocking legitimate landlords.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Fresh Sources Checked

- https://help.zumper.com/hc/en-us/articles/8731474628251
- https://www.zumper.com/blog/is-zumper-reliable/
- https://www.ftc.gov/system/files/ftc_gov/pdf/rental-scams-spotlight-2025.pdf

## Plan Excerpt Used

## The Gap

Zumper just put its catalog inside ChatGPT for hundreds of millions of weekly users. The same catalog contains listings that — per Zumper's own [scam help article](https://help.zumper.com/hc/en-us/articles/8731474628251-Avoid-Rental-Scams-and-Fraud) and [BBB complaints page](https://www.bbb.org/us/ca/san-francisco/profile/rental-listings/zumper-1116-878064/complaints) — are sometimes duplicated, mispriced, or fraudulently re-listed. Inside ChatGPT, the user sees "photos, property details, maps, and pricing" ([Zumper blog](https://www.zumper.com/blog/zumper-launches-app-in-chatgpt/)) but no trust signal: was this listing posted by a verified PMS feed (Rent Manager / MRI / Jurny — see [Zumper PMS integrations](https://www.rentmanager.com/integrations/zumper/))? Is the price flagged as anomalously below-comp? Has the listing photo been seen on a flagged duplicate? Today none of that surfaces inside the AI-conversation experience. **A renter who gets scammed inside ChatGPT becomes a New York Times story Zumper does not survive at the IPO-readiness stage.** This is the gap.

## The Project — `trust-cardamom`

> A per-listing, sub-100 ms trust score (with explanation) that ships beside every Zumper listing — including the ones inside ChatGPT and Zoe — and lets a renter, an LLM, *or* a property manager see *why* a listing should (or shouldn't) be trusted.

**What it is.** A Go + Python service that builds a continuously-updated `ListingTrustGraph` (listings, leasing-agent accounts, photo perceptual hashes, PMS-feed lineage, price-anomaly z-scores, repost velocity) and exposes:
1. `GET /trust/listing/{id}` → `{score: 0.0-1.0, signals: [...], verified_feed: bool, photo_dup_clusters: [...], price_anomaly_sigma: float}` in ≤100 ms.
2. An MCP tool `zumper.trust(listing_id)` callable from inside the Feb 2026 ChatGPT app and from inside Zoe.
3. A landlord-side webhook `POST /trust/feedback` for PMS integrations (`Rent Manager`, `MRI`, `Jurny` — listed at the [Zumper PMS integrations page](https://www.rentmanager.com/integrations/zumper/)) to push *cryptographically-signed* listing claims.

**Why it solves the gap.** Three failure modes from Zumper's [own scam blog](https://www.zumper.com/blog/most-common-rental-scams-and-how-to-avoid-them/) map directly to graph signals:
- *"spammers copy property listing details almost word-for-word"* → photo perceptual-hash duplicate clusters (PDQ / pHash).
- *"duplicate listings (usually lowering prices)"* → price-anomaly z-score per ZIP + bedroom-count cohort.
- *"create accounts using leasing agents' personal information"* → graph-walk on agent-account similarity (login geo, account age, listing burst rate).

The trust score is then the *fingerprint* the ChatGPT app shows: a green "Verified PMS feed via Rent Manager" badge or a yellow "First listing from this account, price 2.4σ below cohort" warning, inside the conversation turn. This is the trust layer Zoe and the ChatGPT app implicitly assumed but never built.

**The "wow" moment.** Anthemos opens ChatGPT, types "@Zumper studios in SOMA under $2,500." Six listings render. Two have a *green crystal* icon — "Verified PMS feed, photos cross-checked, price within ±1σ of cohort." Four have a *yellow crystal*: "Photo cluster match with 3 other listings posted in last 48h" / "Listing price 3.1σ below SOMA studio cohort" / "Agent account 7 days old." He clicks `why?` and sees the actual perceptual-hash collision graph. *That's* the moment — because it ships the AI-first marketplace Anthemos publicly committed to and closes the fraud flank he's getting BBB-complained about.

## Prototype Plan (the shippable demo)

- **CLI:** `trust-cardamom score listings.jsonl --explain --threshold 0.6`
- **Web surface:** `localhost:8788/trust/listing/{id}` returns JSON; `/inspect/{id}` renders an HTML graph view.
- **MCP tool:** `zumper.trust(listing_id)` callable from the ChatGPT app and Zoe.
- **5 demo listings:**
  1. Verified PMS-feed listing from Rent Manager — green badge, all signals positive.
  2. Self-serve listing posted today, price within cohort — neutral.
  3. Photo collision with 3 prior listings in past 48h, price 2.4σ low — yellow.
  4. Agent account 7 days old + ZIP fraud-base-rate elevated + price 3.1σ low — red.
  5. Genuinely cheap legitimate listing (negative z-score, but PMS-signed) — green (asymmetric scoring works).
- **What I measure:**
  - **Precision @ red threshold:** ≥ 0.92 on a labeled fraud-report-derived test set.
  - **Recall on known fraud:** ≥ 0.78 (because scammers adapt and we're optimizing for precision first).
  - **Latency:** p99 < 100 ms for `GET /trust/listing/{id}`.
  - **Renter-side conversion delta:** simulate inside the ChatGPT app — does showing the green-crystal badge increase tour-request rate? (This connects the trust feature to the [Zoe-books-tours capability](https://x.com/i/status/1863976561537413166).)
  - **Volume of moderation tickets prevented:** model how many of the 24-hour-review tickets per the [scam help article](https://help.zumper.com/hc/en-us/articles/231670367-How-can-I-tell-if-a-rental-listing-is-a-scam-) would have been auto-closed by a red trust score.


## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
