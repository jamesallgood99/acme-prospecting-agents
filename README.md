# Acme Corp Prospecting Agents

AI agents that prospect community banks and credit unions at volume. A research agent builds a sourced
dossier from public pages, a snapshot agent sets the institution's call report numbers beside its peers, and
a writing agent drafts a first email from Hannah, Acme Corp's AI agent, to the CFO, CIO or CISO. Code checks
every email and gives it a confidence score from 0 to 100. High-confidence emails send on their own, and
everything else waits for a person. A reply agent sorts what comes back.

**[Open the live demo](https://jamesallgood99.github.io/acme-prospecting-agents/)** · Built by
[James Allgood](https://www.linkedin.com/in/jamesallgood) · Companion to my
[GTM Simulator](https://github.com/jamesallgood99/gtm-simulator) and
[Competitive Intel Tracker](https://github.com/jamesallgood99/competitive-intel-tracker)

![The overview of a 1,000-institution batch: emails sent automatically, emails waiting for a person, institutions stopped at research, and the confidence slider that sets the bar](docs/screenshot.png)

## Why this exists

Every outbound email has to prove someone looked at the account. For a bank, that means reading its call
report, careers page and newsroom, working out which executive owns the problem, ruling out customers and
institutions that just signed with a competitor, and checking every claim. That's 20 to 30 minutes per
institution, or more than 400 hours for a 1,000-account test.

The usual fix is to send templates. The better fix is to let agents do the research and have people review
only the emails that need it. The question every sales leader asks is how you know which ones those are.
This demo answers it with a confidence score built from checks code runs on every email, and a bar you can move.

I ran hyper-personalized agentic email at CompScience on HubSpot, ZoomInfo and Sendoso. This repo rebuilds
the idea in the open for a fictional company, Acme Corp, an AI fraud and risk platform for community banks and
credit unions. Every institution in the demo is fictional and uses `.example` domains.

## What's in the demo

| Tab | What it shows |
|---|---|
| **Overview** | A simulated batch of 1,000 institutions: how many sent on their own, how many need a person, and how many stopped at research. Drag the confidence slider and watch the split change. |
| **Review queue** | Every email in the batch with its score, sorted lowest first. Open one to see the email, the score breakdown and the sources behind it. Filter, search and page through all 1,000. |
| **Worked examples** | Three finished runs and one ready to run, with every fact, check and score visible. |
| **Replies** | Eleven reply categories, with contracts, security reviews, data offers and live buyers handed to a person. |
| **Data sources** | Where the evidence comes from, how many institutions and facts each source fed, and what each source may be used for. Add your own sites to check. |
| **Personas and messaging** | The CFO, CIO and CISO personas, approved proof points and lines, core connectors and banned claims. |
| **Guardrails** | HubSpot BCC logging address, opt-out handling, routing rules, kill switches and the suppression list. |

## How it works

| Agent | What it does | What code checks |
|---|---|---|
| **1 Research** | Turns an institution's call report, careers page, newsroom and security alerts into a sourced dossier: assets, core and digital-banking systems, a trigger under 60 days old, the executive to write to, and topics never to mention. | Drops any fact it can't find word for word on its source page. Stops on existing customers, a competitor contract in the last 12 months, assets over $10 billion or under $500 million, public enforcement actions, competitors and anyone outside the US. |
| **3 Snapshot** | Builds a one-page peer comparison from public call report data only. | Every number traces to a verified fact; the headline never judges; no customer or member data. |
| **2 Writing** | Drafts touch one from Hannah, with the reader as the main character: what they did, the pressure they face, one approved proof point, Acme Corp's connector for their core, and the snapshot link. | Banned claims, a 0 to 10 spam score, length, one link, a source for every claim, the never-mention list. A failed draft gets one rewrite. |
| **Confidence** | Scores every email from 0 to 100. | Facts verified (20), fact confidence (10), trigger freshness (15), persona fit (15), spam score (20), sourced claims and the core connector (20), minus 8 for a rewrite. Any failed check caps the score at 59. |
| **Routing** | A person reviews the first 100 emails. After that, emails at or above the bar send on their own, with a 10% random spot check, and the rest wait for a person. | Sending pauses if the spot-check pass rate drops below 95%, complaints pass 0.1%, or any email mentions an incident or enforcement action. |
| **4 Reply** | Sorts replies into eleven categories, takes the safe action, and hands the rest to a person. | Below 80% confidence, a person decides. |

Each agent is its own prompt with a strict JSON output schema, chained in order. Code, not the model, decides
what passes.

## HubSpot

Every email, automatic or approved, BCCs your HubSpot logging address so it lands on the contact's timeline.
Set the address on the Guardrails tab. HubSpot also manages opt-outs: every footer carries HubSpot's
subscription preferences link, a "stop" reply sets the contact's subscription status, and code checks that
status before every send.

## The data line

The peer snapshot uses public call report data only. Hannah never asks for or accepts customer or member data
by email. When a prospect offers their own data, a person sets up an NDA and a secure transfer.

## Running it

The demo is a single self-contained `index.html`. On GitHub Pages it shows the 1,000-institution batch (generated
in the browser from a fixed seed, so every visitor sees the same run), the worked examples, and every tab.
A six-step tour opens on your first visit; add `?tour` to the URL to open it again. The agents call Claude
through the claude.ai artifact runtime (`window.claude`), so live runs on new institutions and reply routing
work when the page is opened as a Claude artifact. Nothing sends email.

## Pilot design

- 1,000 institutions over four weeks, agentic against a templated control, three touches over about ten days.
- Keep it if the agentic version doubles the template's positive reply rate and books meetings under the target
  cost per opportunity.
- Sending runs on warmed secondary domains with per-inbox caps, a CAN-SPAM opt-out managed in HubSpot, and one
  shared suppression list for customers and competitors.

## License

MIT
