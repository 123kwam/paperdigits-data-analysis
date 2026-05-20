# Business Understanding — Paper Digits Customer Journey Project

## 1. Company Background

**Paper Digits** is an online marketing agency founded six years ago by Wouter Naber and Vincent. They help clients improve performance on their websites by:

- Setting up website tracking
- Collecting and processing behavioural data
- Producing insights
- Attaining commercial goals agreed with each client

Key contacts on this project:

| Name | Role | Involvement |
|------|------|-------------|
| Wouter Naber | Co-founder | Business context, marketing strategy |
| Vincent | Co-founder | Met team in earlier session |
| Alexander van der Linden | Data Analyst | Tracking setup, day-to-day data questions |
| Abe | Data team | Supporting role |

---

## 2. The Core Business Problem

In digital marketing there is a fundamental gap in the **customer journey**:

> Ads are shown → people visit the website → some buy, most do not.

When a visitor does *not* immediately convert, the agency cannot tell which ad channel actually drove future sales. This makes it hard to answer the question every client eventually asks: *"How much money did this channel bring in?"*

The journey is broken further by real-world behaviour:

- People rarely buy on their first visit (they think it over, compare, come back later).
- Return visits often happen on a different device, browser, VPN, or in incognito mode.
- Google Analytics treats these as brand-new sessions, so the journey can never be fully stitched together.

Because stitching the journey is unreliable, Paper Digits' strategy is to **bucket** sessions into journey stages instead, and watch whether the ratios between stages hold steady as ad spend scales.

---

## 3. Current Manual Approach

Today, Paper Digits decides the customer-journey stages **by hand**, based on their opinion of what visitor behaviour means. They typically use three stages:

1. **Engaged visitors** — stayed on the site (e.g. ~20 seconds), viewed content, moved to another page.
2. **Action takers** — performed a high-intent action (add-to-cart for e-commerce; contact form, "get a quote", etc. for B2B).
3. **Purchasers / Leads** — completed the goal action (in this dataset, submitting a lead form to hire a speaker).

Alexander tracks the underlying events in Google Tag Manager, sends them to GA4, and Paper Digits bundles them manually into these stages for client reporting.

**The limitation:** these definitions are based on the team's intuition about the website rather than on what the data actually reveals.

---

## 4. What Paper Digits Wants From Us

Replace the manual, opinion-based stage definitions with **data-driven customer journey stages** derived from the event dataset.

Requirements stated by Wouter in the meeting:

- The output should be a small number of stages — **preferably 2**, but anywhere from 1 to 5 is acceptable if the data justifies it.
- The number and definition of the stages should be **driven by the data**, not by our assumptions.
- Stages must make sense in a marketing context (i.e. they should reflect meaningful differences in visitor intent or behaviour).

---

## 5. The Dataset

Each row in the dataset is one **event** captured from the live tracking setup. Scale is roughly 2.3M rows across ~430K sessions.

### Event types

| Event name | Meaning |
|------------|---------|
| `page_view` | A page on the website was loaded |
| `user_engagement` | Visitor stayed roughly 10 seconds on the page (standardised GA event) |
| `link_click` | Visitor clicked a link (additional context in `link_url`) |
| `lead` | **Target event** — visitor submitted the form (the "purchase" equivalent for this site) |

### Key columns and how to treat them

- **`page_visited`** — full URL of the page where the event occurred. The part *before* the `?` identifies the page; the part *after* contains UTM and tracking noise. Clean it for modelling, but check whether the tail contains useful patterns.
- **`event_name`** — see table above.
- **`event_count`** — sometimes > 1 for a single timestamp. Alexander and Wouter could not fully explain this; it may reflect tracking anomalies. Reasonable to normalise to 1 or treat with caution.
- **`session_source_medium`** — where the visitor came from. **~21% missing**; missing usually means direct traffic (bookmark, typed URL, untracked source).
- **`user_pseudo_id`** — Google's best guess at a device/user. **Wouter's advice: drop this column.** Stitching across devices is unreliable; only ~10% of true journeys can be reconstructed this way.
- **`session_id`** — reliable within a single visit. Safe to use as the unit of analysis.
- **`timestamp`** — event time. Useful for ordering events inside a session.

### Tooling

- Looker Studio is Paper Digits' preferred dashboard tool, but they explicitly said **use whatever works best for visualisation** (Tableau is fine).
- The modelling stack is open — we have already begun with BigQuery for SQL cleaning, Python (Hidden Markov Models via `hmmlearn`) for stage discovery, and Looker Studio for the dashboard layer.

---

## 6. Deliverables

At the end of the project, Paper Digits expects:

1. **A data-driven set of customer-journey stages** (target: 2 stages, range 1–5), with clear definitions of which session behaviours fall into each stage.
2. **A method for classifying any session** in the dataset (and ideally future sessions) into those stages.
3. **A visualisation / dashboard** showing how each marketing channel (`session_source_medium`) distributes across the stages — so Paper Digits can see which channels drive which type of visitor.
4. **A written explanation of the modelling approach** so the result is defensible to clients and reproducible by Paper Digits' team.

---

## 7. What Success Looks Like

The project succeeds when Paper Digits can use our output to have a clearer conversation with their clients about ad spend. Concretely:

- **Stages are interpretable.** A non-technical client should be able to look at the labels (e.g. "browsing" vs "engaged/intent") and understand what each one means.
- **Stages are stable.** The ratios between stages should hold as spend or volume in a channel scales — that is the whole point of using buckets rather than stitched journeys.
- **Channels can be ranked.** Paper Digits can see, per channel, what proportion of its sessions reach each stage. This lets them say things like *"YouTube drives engaged visitors but few action takers — keep it for top-of-funnel, do not expect direct sales."*
- **Bottlenecks become visible.** Where a channel produces engaged visitors but very few of them move to the action stage, Paper Digits can flag this as a website or funnel problem worth investigating.
- **The method outperforms the manual approach.** The stages should be at least as useful as the current hand-picked definitions, and ideally reveal patterns the manual approach missed.

In one sentence: **success is giving Paper Digits a defensible, data-driven view of where each visitor sits in the funnel, so they can advise clients on where to spend and where to stop spending.**

---

## 8. Constraints and Things to Watch

- **No user-level tracking.** Treat each `session_id` as the unit of analysis; do not try to stitch journeys via `user_pseudo_id`.
- **Direct traffic is large.** Roughly 1 in 5 sessions has no source attribution — the analysis must still work for these.
- **Live tracking is imperfect.** Event counts and timestamps occasionally behave oddly; build the pipeline to tolerate noise rather than assume clean data.
- **Stage count should be small.** Wouter prefers 2 stages for simplicity; only justify more if the data clearly supports it.

---

## 9. Working Cadence

- **Weekly check-in:** Thursdays, ~30 minutes, with Alexander and Wouter.
- Skip the meeting if there are no blocking questions — let them know in advance.
- Urgent questions between meetings go to Alexander by email.
- Slides from the kickoff (Wouter's marketing context deck) will be shared with the team.
