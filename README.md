# quoteloop

**An AI quote desk for travel agencies: one trip request in, comparable supplier quotes out, and a person approves every email.**

> **Status, 23 December 2026: build starting.** This repo currently holds the design below and the test emails. The code is being added block by block. The checklist at the end shows what works today.

## The problem

An agency selling a custom trip asks several local operators for prices by email. The replies come back in every shape: a price per couple instead of per person, dates that are one day off, a total in lakh rupees, two hotel options, a revised price on top of an old one, or just more questions. Someone has to read them all, chase what is missing, convert the currencies and work out which quotes can be compared.

quoteloop is designed to do that reading and chasing, and to leave the decisions to the agent. Suppliers install nothing. They reply to an email as they always have.

## How it will work

1. The agent enters one trip request.
2. quoteloop drafts a quote request for each supplier. The agent approves the drafts before anything is sent.
3. The agent pastes in the replies, and Claude turns each one into structured fields. Anything the supplier did not state stays empty.
4. If a detail is missing or wrong, quoteloop drafts a follow-up for approval.
5. Usable quotes are converted to one currency and compared side by side.
6. The agent picks a supplier and sets a markup, and quoteloop drafts the customer quote.

## Design

```
agent's browser ────> web.py (FastAPI) ──┐
                                         ├──> desk.py ──> reader.py (Claude + rates.py)
supplier inbox <───── mailer.py ─────────┘            ──> rules.py  (checks, ranking, markup; no AI)
                                                      ──> writer.py (email drafts)
                                                      ──> store.py  (all SQL) ──> PostgreSQL
```

**The model reads and writes. Code decides.** Claude extracts fields and drafts emails. Exchange rates, checks, ranking and markup are handled by ordinary code that can be tested, with money stored as exact decimals.

**Nothing sends without approval.** Each draft needs a person to approve it, and the mailer refuses any address that is not on an allowlist.

**One approval sends one email.** Approval claims the draft with a single atomic database update, so two clicks at the same moment cannot both send. If the app crashes mid-send, the draft is flagged for a person to check and is never resent automatically.

**Missing means empty.** A guessed price is worse than no price, so unstated fields must come back as null.

## Test data

[`data/emails.json`](data/emails.json) holds one Sri Lanka trip request and ten supplier replies, each with its correct answer and the trap it sets. All of them are made up, including the company names.

| # | What makes it hard |
|---|---|
| 1 | Nothing: the baseline, with everything stated clearly |
| 2 | Only questions, no price |
| 3 | Quotes different dates from the ones requested |
| 4 | A refusal |
| 5 | Priced per couple, not per person |
| 6 | A one-day activity priced in Sri Lankan rupees |
| 7 | A revised price above an older one in the same thread |
| 8 | Two options, only one matching the request |
| 9 | Hinglish, "85k" and a date with no year |
| 10 | Only a total, written in lakh |

The plan is to run each email ten times, because one correct answer does not show that a model is reliable. Results will be published here once they have been measured.

## Stack

Python, Claude API, Pydantic, FastAPI and PostgreSQL.

## Progress

- [x] Test emails with an answer key
- [ ] Reader: email to structured quote, with exchange rates
- [ ] Evaluation: 10 emails, 10 runs each
- [ ] Database and web page
- [ ] Supplier requests, follow-ups and customer quote drafts
- [ ] Approval and sending
- [ ] Demo recording

## Not in this version

- Reading an inbox automatically: replies are pasted in.
- Booking or payments.
- Real users: this is a portfolio project and no agency uses it yet.

## How it is built

I design the system, write the specs and set the tests. AI coding tools write most of the code, and I review it.
