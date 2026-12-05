# Playbooks

Step 1 of the build, pre-filled for common dashboards. Start from the closest one, then change it to
the user's data: their metric names, targets and problems. A playbook is a first draft of the four
lists (question, numbers, problem rules, actions), not a template to paste. Thresholds are
defaults; replace them with the user's.

| Dashboard | Question | Numbers (3–6) | Problems (as rules) | Main view |
| --- | --- | --- | --- | --- |
| Web analytics | How many came, from where, did they do the thing? | visitors · pageviews · conversion · top source · live | visitors down >30% vs same elapsed time last period on a base ≥ 100; a source driving ≥10% drops to 0; tracking silent >2 h in business hours | visitors over time, previous period dashed, launch markers |
| SaaS revenue | Is revenue growing, and what moved it? | MRR · net new MRR · churn · ARPA · customers | net new MRR < 0 month to date; monthly churn >5%; one customer >20% of MRR; failed payments unretried >3 days | MRR over 12 months plus movement (new, expansion, contraction, churn) |
| Product | Are people using it, and where do they drop? | active users · activation · week-4 retention · key action per user | activation under target 3 days running; a funnel step <50% of normal; newest cohort retention below median | funnel for the core flow, cohort grid |
| E-commerce | Are we selling, and what? | revenue · orders · AOV · conversion · refunds | conversion down >25% vs same weekday; top product out of stock; refunds >3%; checkout errors >1% | revenue by hour or day vs last week; top products with stock |
| Ads | Is each campaign spending well, and which needs me today? | spend · leads · cost per lead (lower is better) · CTR · budget runway | CPL >1.2× target on 2 of 3 days; pacing >110% of budget; spend with zero leads for 48 h | CPL heatmap (campaigns × days); runway as bullet graphs |
| AI usage | What are we spending on models, is it worth it? | cost · tokens in/out · requests · cost per successful task · error rate | daily cost >1.5× 7-day median; errors >2%; one model or user >50% of cost; p95 over target | cost by day stacked by model (six at most), leaderboard; "data through <time>" |
| Ops and uptime | Is anything broken right now, since when? | overall state · services down · p75 latency · error rate · open incidents | any service down; latency >2× baseline for 10 min; errors >1%; a missed cron or queue run | one row of daily bars per service; open incident timeline |
| Support | Are we answering fast enough, what's piling up? | open tickets · first response time · resolution time · backlog age · CSAT | first response over SLA; backlog older than N days growing; CSAT drops below a threshold | backlog by age, queue by owner with actions |
| Finance | Where is the money going vs plan? | revenue · expenses · net · burn · runway | spend over budget on a category; runway under N months; an unusual transaction | cash flow over time, category breakdown vs budget |
| Admin / ops overview | What needs me right now? | count per queue · oldest item age · SLA breaches | any queue over its SLA | the problem list itself, each row with its action |

For each: the **action** for a problem is part of the design, not an afterthought (remind, retry,
open the record, page the owner). The monitoring variants (ops, ads, support, admin) put the
problem view above the fold and the trend chart below it; the analytics variants (web, product,
revenue) lead with the tile-driven chart.
