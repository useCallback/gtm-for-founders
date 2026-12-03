# Chapter 32: Product blueprint: agents, data, workflows, guardrails, evals

*Part 7 · Building an AI CMO*

> Pixel's blueprint: a helpful machine with clear rules and a human at the wheel.

**Pixel:** “This is how you build someone like me — with memory, skills, guardrails and tests.”

## In plain English

This chapter is a product spec for building an ‘AI CMO’ — an AI system that runs the GTM loop alongside a founder. It explains the data it needs (its ‘brain’), the specialised agents, the weekly loop, guardrails that keep it safe, and how to test whether it's any good.

## In this chapter you'll learn

- Who the AI CMO is for and its job
- The core data model (the ‘GTM Brain’)
- Each agent module and what it does
- The weekly loop
- Guardrails and evaluation
- Moats, packaging and build order

This chapter turns the book into a product spec. The thesis: **a useful AI CMO is not a content generator; it is a diagnostic, planning, execution, and accountability system built on a structured model of the founder’s GTM.**

### 32.1 Who the product is for, and the job

**User:** technical or domain-expert founder, 0–50 customers, no marketing background, no mentors, 5–20 hours/week for GTM.

**Job to be done:**

> When I’ve built something but don’t know how to get customers, help me decide what to do this week, do the heavy lifting where AI is reliable, and keep me honest — so I get to my first customers and a repeatable channel without wasting months.

**Why founders would pay:** speed to first customers, avoiding expensive mistakes, accountability, a “senior marketer’s judgment” on tap, and execution leverage.

### 32.2 Principles

1. **Diagnose before prescribing.** Start from the 30 problems (Ch. 2) and the stage model (Ch. 3).
2. **Smallest next experiment.** Every output ends with one concrete, time-boxed action.
3. **Evidence over eloquence.** Tie recommendations to the founder’s own data and customer language; label assumptions.
4. **Human-in-the-loop for anything public or outbound.** Drafts, not autopilot, until trust and quality are earned.
5. **Teach while doing.** Explain the “why” so the founder gains marketing judgment (the real moat).
6. **Honest about uncertainty.** Benchmarks are ranges; say so.
7. **Opinionated defaults, customizable.** One primary channel, 90-day horizon, narrow ICP.

### 32.3 The core data model (the “GTM Brain”)

A structured, versioned knowledge base per founder/company:

**Template:**

```
Company: product, stage, pricing, team, constraints (time, budget, skills, language, geography)
ICP: segments, personas, triggers, anti-ICP, 200-name target list
Customer insight: interviews (transcripts, tags), VOC quote bank, JTBD statements, objections
Competitors/alternatives: table + positioning notes + pricing
Positioning: statement, messaging house, proof assets, headline library
Offer & pricing: tiers, experiments, unit economics
Channels: plan, status, weekly effort, results
Assets: posts, pages, emails, scripts, decks, case studies
Pipeline: leads, accounts, interactions, stages, lost reasons (CRM-lite)
Experiments: briefs, results, learnings
Metrics: weekly snapshots, funnel, cohorts
Visibility: AI-search prompt set, results over time, third-party mentions
Calendar/cadence: commitments, completion history
```

Every module reads from and writes to this model so context accumulates (the main advantage over generic chat).

### 32.4 Modules (agents) and what each does

| Module | Inputs | Outputs | Human checkpoint |
| --- | --- | --- | --- |
| **1. Onboarding & diagnosis** | Founder interview, product link, constraints | Stage, top-3 problems from the 30-list, 90-day goal | Confirm assumptions |
| **2. ICP & market** | Product, early customers, research | Segment scoring, beachhead pick, 200-name list builder | Approve beachhead |
| **3. Discovery coach** | ICP, target list | Outreach to book interviews, scripts, transcript analysis, quote bank, JTBD, synthesized insights | Founder runs calls; reviews synthesis |
| **4. Positioning studio** | Insights, alternatives | Positioning statement, messaging house, headline variants, “skeptical buyer” stress tests | Choose/edit |
| **5. Offer & pricing advisor** | Value estimates, costs, comparisons | Tier proposals, unit economics, founding-customer offers | Decide price |
| **6. Channel strategist** | Motion matrix inputs | Primary/secondary channel with rationale; 90-day plan | Approve |
| **7. Content engine** | Pillars, VOC, product data | Idea backlog, drafts, repurposing (1→10), content calendar, hooks, scripts | Edit/approve before posting |
| **8. SEO/GEO engine** | Keyword/question research, prompt set | Page briefs, structured outlines, schema suggestions, AI-visibility audits, citation-gap lists, third-party mention targets | Approve; add proprietary insight |
| **9. Outbound studio** | Target list, signals | Signal detection, message variants, sequences, reply classification, suggested replies, deliverability checks | Approve sends; founder handles hot replies |
| **10. Sales assistant** | Call recordings/notes, CRM | Call prep, recap emails, objection library, proposal/pilot drafts, mutual action plans | Review before sending |
| **11. Lifecycle & proof** | Usage data, customers | Onboarding sequences, health alerts, case-study interviews and drafts, referral asks | Approve |
| **12. Analyst & coach** | Metrics, experiments, calendar | Weekly review, bottleneck diagnosis, experiment ranking (ICE), accountability nudges, monthly strategy review | Founder commits |
| **13. Partnerships & community** | ICP, ecosystems | Partner target lists, pitch drafts, partner kits, community map and participation plans | Approve outreach |
| **14. Regional/local adapter** | Country/language/channel config | Local-language variants, channel norms, payment/billing considerations | Native-speaker review |

### 32.5 The weekly loop (the product’s heartbeat)

**Template:**

```
Monday: "Here's your dashboard. Your bottleneck is X (evidence). 
         This week's one experiment: Y. Time needed: Z hours. Drafts are ready."
Tue–Thu: Founder executes; AI prepares assets, handles research, drafts replies, logs data.
Friday: "What happened? Log results." AI summarizes, extracts learning, updates the GTM Brain.
Next Monday: loop with updated priorities.
```

Make the **Monday brief** the hero feature; it creates habit and trust.

### 32.6 Example prompts/specs for key agents

**Diagnosis agent (system prompt sketch)**

- Role: senior GTM advisor to a solo technical founder.
- Method: collect stage, ICP clarity, offer, channel activity, funnel numbers, time/budget; map to the 30 problems; rank by *impact on the next 90 days*; propose the smallest experiment per top problem.
- Constraints: ask at most 5 questions at a time; show assumptions; cite which book chapter/playbook applies; never invent metrics.

**Interview analysis agent**

- Input: transcripts. Output: themes with counts, verbatim quotes with timestamps, pains/triggers/alternatives/objections, contradictions, and “what we still don’t know.” Never merge distinct quotes into synthetic ones.

**Outbound agent**

- Input: ICP, signal list, offer, tone. Output: 3 variants per segment with *specific, verifiable* signals; reject personalization that can’t be sourced. Include compliance checks (opt-out, authentication reminders, volume caps).

**GEO agent**

- Input: category, ICP, competitors. Output: prompt set (30–50 buyer questions), automated runs, mention/citation tracking, competitor share of voice, content briefs for gaps, third-party mention opportunities.

### 32.7 Guardrails

- **No fabrication:** statistics, quotes, testimonials, or customer names must come from verified sources or the founder.
- **Compliance by default:** anti-spam rules, privacy laws, platform terms; refuse or warn on risky tactics (scraping private data, fake reviews, deceptive personas, mass unsolicited DMs that violate platform terms).
- **Disclosure:** AI-generated outreach and testimonials rules; honesty about AI use where required.
- **Privacy:** customer transcripts and CRM data isolated per tenant; encryption; deletion on request; explicit consent for call recording.
- **Safety nets:** send limits, approval gates, domain health monitors, kill switches.
- **Honesty about outcomes:** never promise results; show ranges and uncertainty.

### 32.8 Evaluation: how to know the AI CMO is good

**Quality evals (offline)**

- *Positioning test set:* real companies with known good/bad positioning; does the agent identify weaknesses a senior marketer would?
- *Interview synthesis accuracy:* compare themes against human-coded transcripts; check quote fidelity (no hallucinated quotes).
- *Outbound quality:* human raters score relevance, truthfulness of signals, tone; measure reply rates in controlled tests.
- *Diagnosis accuracy:* given founder scenarios, does the problem ranking match expert consensus?

**Outcome metrics (online)**

- Time to first 10 customers (cohort vs. baseline).
- Weekly active founders completing their weekly experiment.
- Experiments run per founder per month and % with documented learning.
- Quality of pipeline: positive reply rate, calls booked.
- Founder confidence/NPS and “did this save me from a mistake?” feedback.
- Retention (do founders keep using it after 90 days?).

**Failure analysis:** log every recommendation, outcome, and founder override; cluster failures; update playbooks.

### 32.9 Differentiation and moats

- **Structured GTM Brain** that compounds with use (switching costs).
- **Opinionated playbooks by stage/segment/region** (e.g., COD merchant platforms, clinic AI agents, dev tools) that general chatbots lack.
- **Execution integrations** (CRM, email, social, WhatsApp, analytics).
- **Proprietary benchmark data** (anonymized, aggregated experiment results by segment).
- **Community and mentorship layer** (peer founders, expert office hours) to address the “no mentors” problem.
- **Regional depth** (language, channels, payment norms) where global tools are weak.

### 32.10 Packaging and GTM for the AI CMO itself (eat your own cooking)

- **ICP:** technical founders with a shipped MVP and 0–20 customers; possibly vertical (e.g., “AI founders,” “Shopify-style app builders,” “MENA SaaS founders”).
- **Offer:** a 30-day “first 10 customers” program with weekly briefs and a done-with-you outbound sprint; paid from day one.
- **Pricing:** monthly subscription + optional concierge tier; consider outcome-linked components later.
- **Channels:** founder communities, indie hacker forums, X/LinkedIn build-in-public, partner with accelerators, incubators and dev-tool communities; publish the book (or a version of it) as a lead magnet; run weekly public teardowns of founder GTM.
- **Proof:** founders’ before/after funnel metrics and timelines.

### 32.11 Build order (MVP → v1 → v2)

**MVP (4–6 weeks):**

1. Onboarding + diagnosis (30-problem model).
2. Interview analysis + quote bank.
3. Positioning studio.
4. Weekly brief (dashboard from manual inputs + experiment suggestions).
5. Outbound drafting (no auto-send).

**v1 (next 8–12 weeks):**

6. CRM-lite pipeline and reply classification.
7. Content engine with calendar and repurposing.
8. GEO audits.
9. Integrations (email/calendar/WhatsApp), analytics ingestion.

**v2:**

10. Auto-experiment tracking and benchmarking.
11. Partner/community agent.
12. Multi-language/regional adapters.
13. Team features and agency handoffs.

## Key takeaways

- The human approves; the AI prepares.
- A shared data model makes every agent smarter.
- Evaluate with real outcomes, not just nice-looking drafts.

---
Source: https://usecallback.github.io/gtm-for-founders/#ch32
