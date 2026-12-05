# TENB — Tenable Holdings, Inc.

> ⚠️ **Data-quality WARN** from `minervini_superperformance.sql` (`company_quality.worst
> = 'WARN'`). The flag is narrow and old: two `quarters_do_not_sum` rows on
> `eps_diluted` / `eps_basic` at **period_end 2018-12-31, "off by 37.7%"** — seven
> years before this window opens. Nothing in 2023–2026 is flagged. Even so, the
> derived `quarterly_wide` actuals are **not** used below.
>
> **The guided-vs-actual table is filings-only.** Tenable prints the guide in one
> 8-K and the outcome for the same period in the next one — *"Revenue was $268.5
> million"*, *"Non-GAAP diluted earnings per share was $0.51"*. Both sides of every
> comparison here are quoted from the company's own releases. This is the
> [[TXN]]-style exception to the no-scoring rule, invoked deliberately and stated.

> 🔧 **CORRECTION (2026-10-28).** This note previously argued the beats were *shrinking*
> ("The beats are smaller than they were") and projected that the Q3 2026 guide of
> $270.0–273.0M / $0.49–0.52 "is beaten by ~$2–3M and ~3–5c". The 2026-10-28 release
> shows otherwise: Q3 revenue **$276.4M** (+$3.4M over the top) and non-GAAP EPS
> **$0.63** (**+11c** over the top, the joint-largest beat in the window since Q4'23).
> It also contradicts the note's "growth decelerating 11% → 9.6% → 8.6%" and "customer
> adds falling 502 → 406 → 381" reads: revenue growth was **9.5%** and new enterprise
> platform customers **413**. Both lines are revised below; the earlier text is kept
> in the catch (item 6) as the record of having been wrong.

**Guidance metric:** **next-quarter and full-year revenue**, **non-GAAP income from
operations**, **non-GAAP net income**, and **non-GAAP diluted EPS**, all as explicit
dollar ranges; plus full-year **unlevered free cash flow** and — until 2026-02-04 —
full-year **calculated current billings (CCB)**. Delivered as a plain
`Financial Outlook` bullet list, one block for the quarter and one for the year.
Not a table, so the pipe-stripping failure mode (§4 mode 2) never applies here;
`--plain` returned all 15 filings clean on the first `--refresh` run.

Read from **all 15** 8-K 2.02 exhibits, 2023-11-01 .. 2026-10-28. Extracted 2026-10-28.

*Amended 2026-10-28: re-read all 15 filings with `--refresh`; one new filing (2026-10-28, Q3 2026 results and Q4/FY26 outlook). Added its walk rows and CSV rows; see the correction banner. No TENB section exists in `_AUDIT_FIXES.md`.*

*Amended 2026-10-16: re-read all 14 filings with `--refresh`; no filing newer than 2026-07-29 exists, so the walk is unchanged and nothing in it was contradicted. Every actual in the walk table was re-checked against the release text. Added the machine-readable `data/TENB.csv` (it did not exist) and the Data cautions section.*

## The walk

### Next-quarter guides, and the outcome the company itself printed

Guide from the filing in column 1; actual from the *following* release, quoted.

| Filed | Guide for | Revenue guided | Revenue actual | nG-EPS guided | nG-EPS actual |
|---|---|---|---|---|---|
| 2023-11-01 | Q4 2023 | $204.0–208.0M | **$213.3M** | $0.13–0.14 | **$0.25** |
| 2024-02-06 | Q1 2024 | $212.0–214.0M | **$216.0M** | $0.16–0.18 | **$0.25** |
| 2024-05-01 | Q2 2024 | $217.0–219.0M | **$221.2M** | $0.22–0.24 | **$0.31** |
| 2024-07-31 | Q3 2024 | $222.0–224.0M | **$227.1M** | $0.28–0.30 | **$0.32** |
| 2024-10-30 | Q4 2024 | $229.0–233.0M | **$235.7M** | $0.33–0.35 | **$0.41** |
| 2025-02-05 | Q1 2025 *(ex-Vulcan)* | $232.0–234.0M | — | $0.28–0.30 | — |
| 2025-02-07 | Q1 2025 *(incl. Vulcan)* | $233.0–235.0M | **$239.1M** | $0.26–0.27 | **$0.36** |
| 2025-04-29 | Q2 2025 | $241.0–243.0M | **$247.3M** | $0.29–0.31 | **$0.34** |
| 2025-07-30 | Q3 2025 | $246.0–248.0M | **$252.4M** | $0.36–0.37 | **$0.42** |
| 2025-10-29 | Q4 2025 | $249.1–253.1M | **$260.5M** | $0.39–0.43 | **$0.48** |
| 2026-02-04 | Q1 2026 | $257.0–260.0M | **$262.1M** | $0.39–0.42 | **$0.47** |
| 2026-04-29 | Q2 2026 | $263.0–266.0M | **$268.5M** | $0.46–0.48 | **$0.51** |
| 2026-07-29 | Q3 2026 | $270.0–273.0M | **$276.4M** | $0.49–0.52 | **$0.63** |
| 2026-10-28 | Q4 2026 | $277.0–280.0M | *open* | $0.56–0.58 | *open* |

**Twelve measured quarters. Twelve finishes above the top of both ranges.** Not one
landed inside a range, let alone below it. The company's own language tracks it:
*"Tenable Exceeds Q3 Revenue and Profit Expectations"* (2025-10-29), *"we beat all
of our guided metrics during the quarter"* (2025-07-30), *"better-than-expected
results across all of our guided metrics"* (2026-02-04).

### Full-year guides — the revision history

| Filed | FY | CCB | Revenue | Non-GAAP EPS | uFCF |
|---|---|---|---|---|---|
| 2023-11-01 | 2023 | $862.0–870.0M | $789.4–793.4M | $0.68–0.69 | $168.0–173.0M |
| *actual* | 2023 | **$873.3M** | **$798.7M** | **$0.80** | — |
| 2024-02-06 | 2024 | $982.0–992.0M | $895.0–905.0M | $1.03–1.10 | $220.0–230.0M |
| 2024-05-01 | 2024 | $986.0–994.0M ↑ | $900.0–908.0M ↑ | $1.08–1.12 ↑ | $220.0–230.0M |
| 2024-07-31 | 2024 | **$957.0–967.0M ↓↓** | **$889.0–895.0M ↓** | $1.16–1.19 ↑ | $225.0–235.0M ↑ |
| 2024-10-30 | 2024 | $957.0–967.0M = | $893.3–897.3M ↑ | $1.21–1.23 ↑ | $225.0–235.0M = |
| 2025-01-06 | 2024 | *affirmed* — see below | *affirmed* | *affirmed* | *affirmed* |
| *actual* | 2024 | **$969.5M** | **$900.0M** | **$1.29** | **$237.8M** |
| 2025-02-05 | 2025 | $1.040–1.055B | $971.0–981.0M | $1.52–1.60 | $285.0–295.0M |
| 2025-02-07 | 2025 | $1.045–1.060B ↑ | $975.0–985.0M ↑ | **$1.41–1.49 ↓↓** | **$265.0–275.0M ↓↓** |
| 2025-04-29 | 2025 | $1.025–1.045B ↓ | $970.0–980.0M ↓ | $1.44–1.52 ↑ | $265.0–275.0M = |
| 2025-07-30 | 2025 | $1.038–1.048B ↑ | $981.0–987.0M ↑ | $1.45–1.53 ↑ | $265.0–275.0M = |
| 2025-10-29 | 2025 | $1.040–1.048B ↑ | $988.0–992.0M ↑ | $1.51–1.54 ↑ | $265.0–275.0M = |
| *actual* | 2025 | **$1.049B** | **$999.4M** | **$1.59** | **$277.0M** |
| 2026-02-04 | 2026 | **discontinued** | $1.065–1.075B | $1.81–1.90 | $285.0–295.0M |
| 2026-04-29 | 2026 | — | $1.068–1.078B ↑ | $1.90–1.98 ↑ | $285.0–295.0M = |
| 2026-07-29 | 2026 | — | $1.075–1.081B ↑ | $1.95–2.00 ↑ | $289.0–295.0M ↑ |
| 2026-10-28 | 2026 | — | $1.084–1.087B ↑ | $2.16–2.19 ↑ | $289.0–295.0M = |

Full-year outcomes also cleared the top of the final guide every time: FY23 revenue
$798.7M vs $789.4–793.4M; FY24 $900.0M vs $893.3–897.3M; FY25 $999.4M vs
$988.0–992.0M. Same on EPS and on CCB in both years it was guided.

## ⚠️ The catch — an unbroken beat streak sitting on a bar that was cut three times

A two-filing read (2023-11-01 and 2026-10-28) sees revenue guidance rise from
~$790M to ~$1.09B and twelve straight beats, and concludes the guide is simply
sandbagged and monotonically rising. The middle of the file says otherwise. **The
company lowered its own outlook three separate times inside this streak, and one
of those cuts is not in an earnings release at all.**

**1. FY24: the top line was cut ~$29M in billings and ~$11M in revenue while EPS was
raised in the same breath (2024-07-31).** CCB went from $986.0–994.0M to
$957.0–967.0M — the low end dropped $29M — and revenue from $900.0–908.0M to
$889.0–895.0M. In the *same* bullet list, non-GAAP EPS went up, $1.08–1.12 →
$1.16–1.19. Demand guidance down, profit guidance up. FY24 revenue finished at
$900.0M, which is inside the *original* February range and above the July one — so
a first-and-last read scores FY24 "as guided" and never sees the cut.

**2. FY25: two filings 48 hours apart with two different years (2025-02-05 →
2025-02-07).** The Q4'24 earnings release on 2025-02-05 says *"Our financial outlook
excludes the impact of the potential acquisition of Vulcan Cyber, which we expect to
close shortly"* and guides FY25 EPS $1.52–1.60, uFCF $285.0–295.0M. On 2025-02-07,
*"Tenable Completes Acquisition of Vulcan Cyber"* — a separate 8-K, the §4 mode-3
pattern — restates it: *"Our financial outlook below reflects the impact of Vulcan
Cyber."* Revenue and CCB go **up**; EPS goes to **$1.41–1.49** and uFCF to
**$265.0–275.0M**. Vulcan cost ~11c of FY25 EPS at the midpoint and $20M of uFCF.
Which FY25 EPS guide you quote depends on which of two filings in the same week you
picked. The post-Vulcan guide never regained the pre-Vulcan high end: it peaked at
$1.51–1.54 (2025-10-29). FY25 actual was **$1.59** — inside the guide Tenable gave
*before* the deal and above every guide it gave after.

**3. FY25 was cut again on 2025-04-29**, the quarter it beat: CCB $1.045–1.060B →
$1.025–1.045B, revenue $975.0–985.0M → $970.0–980.0M. Q1 beat, the year came down.
It was rebuilt over the next two quarters.

**4. The 2025-01-06 filing is not an earnings release and is easy to skip.** It is
headed *"TENABLE ANNOUNCES THE PASSING OF CHAIRMAN AND CEO AMIT YORAN"*, and it
carries a guidance affirmation in one sentence: *"Based on our preliminary results
for the Q4 and the full year, the company expects to meet or exceed the financial
guidance we provided in the press release issued on Oct. 30, 2024."* It also records
that Steve Vintz (CFO) and Mark Thurmond (COO) were made **Co-CEOs on December 5,
2024**, and they still sign the guidance in 2026-07-29 — the CEO search announced
here produced no separately-filed 2.02 outcome in this window.

**5. CCB — one of the guided metrics for the whole window — was retired on
2026-02-04, with a reason.** *"changes in billing duration due to the shift to annual
installment billing is creating negative distortion in calculated current billings
that fails to accurately represent our growth rate, and we have transitioned away
from relying on calculated current billings to monitor performance of our business.
Consequently, we will no longer provide a specific guidance range for calculated
current billings in 2026 and forward."* It adds an unrangeable substitute: *"we
expect full year 2026 calculated current billings will be in line with current
consensus expectations, despite the anticipated billings duration headwinds."* This
is **not** a withdrawal of guidance (§5 rule 4) — revenue, margin, EPS and uFCF
ranges all continue. It is the deliberate removal of the one forward demand metric,
one year after that metric was cut twice.

**6. The beats were getting smaller — until Q3'26 (see 🔧 banner).** Revenue above the top of the range:
$5.3M (Q4'23), $2.0M, $2.2M, $3.1M, $2.7M, $4.1M, $4.3M, $4.4M, $7.4M, $2.1M, $2.5M,
$3.4M (Q3'26). EPS above the top: 11c, 7c, 7c, 2c, 6c, 9c, 3c, 5c, 5c, 5c, 3c, **11c** (Q3'26). The Q4'23
outcome — $0.25 against a $0.13–0.14 guide — was the high-water mark, and nothing came
close until Q3'26 matched its 11c. The previous version of this note said "on the current cadence the Q3 2026 guide of
$270.0–273.0M / $0.49–0.52 is beaten by ~$2–3M and ~3–5c." **It was wrong on EPS:**
Q3'26 landed at $276.4M / $0.63, an 11c beat. Non-GAAP operating margin was 27.1% vs
23.3% a year earlier, and non-GAAP income from operations $74.9M against a $66.0–69.0M
guide. The shrinking-beat pattern did not hold; the Q4'26 guide ($277.0–280.0M /
$0.56–0.58) sets the next test.

## Catalyst

**The thing:** the Q4 2026 print and the full-year 2026 close. **No forward-dated event
is named in the 2026-10-28 release** beyond the guided periods and the earnings call held
that day (4:30 p.m. ET). Its business highlights are named but undated: **Anthropic's
Claude Mythos** integrated into Tenable One Adversary View, the **CyberAgents Exchange**
registry, **Tenable Hexa AI** always-on agents, the **Project Watershed** initiative, an
upsized **$800 million convertible senior notes** offering with a new **$400 million
secured revolving credit facility**, and **6.8 million shares repurchased for $223.8
million** (5.3 million of them, $170.5M, alongside the notes). None carries a future date.

**The test:** the company's own dated numbers.

- **Quarter ending December 31, 2026** — *"Revenue in the range of $277.0 million to
  $280.0 million… Non-GAAP diluted earnings per share in the range of $0.56 to $0.58"*
  (2026-10-28). Q3'26 landed at $276.4M / $0.63, so the Q4 revenue guide sits barely above
  Q3's actual, and the EPS guide is **below** it.
- **Year ending December 31, 2026** — *"Revenue in the range of $1.084 billion to
  $1.087 billion… Non-GAAP diluted earnings per share in the range of $2.16 to $2.19…
  Unlevered free cash flow in the range of $289.0 million to $295.0 million"*
  (2026-10-28). The uFCF range is unchanged from 2026-07-29.

**One dated event was named and has already passed, and its output is absent from
the filings.** From 2026-04-29: *"Announced our upcoming investor day on **May 21,
2026**, where we will discuss our exposure management leadership position, AI
strategy, platform innovation roadmap, market opportunity and **long-term financial
targets**."* No 8-K 2.02 exhibit in this window reports those long-term targets —
neither the 2026-07-29 nor the 2026-10-28 release mentions the investor day or any multi-year figure.
Whatever was said on May 21 is not in the 2.02 record; it is not in this note either.

The named driver, consistent across the last three filings and attributed by the
Co-CEOs: **Tenable One platform consolidation, priced by AI exposure.** 2025-10-29:
*"strong demand for our Tenable One Exposure Management platform… the industry's
shift toward a more preemptive approach."* 2026-04-29: *"the growing market
realization that exposure management is essential in an AI-accelerated threat
landscape."* 2026-07-29: *"As AI reshapes the attack surface faster than most
organizations can respond, we believe customers are increasingly choosing Tenable
One."* 2026-10-28: *"Customers are moving from conversation to commitment, and this
quarter that increasingly meant expanding their relationship with Tenable One."*
Customer adds are filed each quarter: **502** new enterprise platform customers in
Q4'25, **406** in Q1'26, **381** in Q2'26, then **413** in Q3'26 — the decline stopped;
net new six-figure customers **5 → 43 → 32 → 39**. Dollar-based net expansion rate was
**107%**, vs 106% in Q2'26.

**What would kill it:** see the list below.

## Test / what would kill it

1. **Any quarter that lands inside or below the guided range.** Twelve for twelve
   above the top of both ranges is the whole thesis. The first in-range print breaks
   a pattern the company has maintained through a CEO death, two acquisitions and a
   metric retirement.
2. **A repeat of 2024-07-31 — revenue or uFCF guidance cut while EPS is raised.**
   That combination happened once and marked the point where the FY24 top line was
   pulled down $30M in billings. Margin bought with demand is the failure mode to
   watch, and the 2026 walk is the setup for it: non-GAAP operating margin went
   19.3% → 24.7% in Q2'26 and 23.3% → 27.1% in Q3'26 while revenue growth ran **11% →
   9.6% → 8.6% → 9.5%** over the last four quarters (Q3'26 ticked back up, which
   weakens but does not remove the setup). Six straight raises to the full-year EPS
   guide since the 2025-02-07 cut (2025-04-29, 07-30, 10-29, 2026-04-29, 07-29,
   10-28; FY26 EPS $1.81–1.90 → $2.16–2.19 across 2026) is the shape of the 2024 cut.
   Also note the Q4'26 guide implies non-GAAP operating margin of ~24–25%
   ($67.1–70.1M on $277.0–280.0M), below Q3's 27.1%.
3. **Growth breaking 8%.** Revenue growth in the filings: 15%, 16%, 14%, 13%, 13%,
   11%, 11%, 12%, 11%, 11%, 9.6%, 8.6%, 9.5%. The FY26 guide of $1.084–1.087B against
   FY25's $999.4M is 8.5–8.8%, implying Q4'26 growth of about 6.5–7.5% against Q4'25's
   $260.5M (arithmetic on filed figures). A quarter under 8% puts the FY26 range at its
   low end.
4. **Customer adds.** 502 → 406 → 381 → 413 new enterprise platform customers, and
   six-figure net adds 5 → 43 → 32 → 39. The decline reversed in Q3'26; a renewed fall
   in both undercuts the *"customer conversations are converting into action"* claim from
   2026-07-29 and 2026-10-28 regardless of what revenue does, because revenue is ratable and lags.
5. **Silence on the May 21, 2026 long-term targets.** They were promised in a filing
   and have not appeared in one. The Q3 2026 release (2026-10-28) still does
   not state them; that is a second data point, not an oversight.
6. **An acquisition announced without a restated outlook.** Vulcan Cyber was
   repriced in a separate 8-K two days later, and Apex Security (completed, filed
   2025-07-30) was folded in with no separate guidance filing at all. A deal that
   closes with neither treatment removes the ability to tell organic from acquired
   in the guide.

## Data cautions

- **Splits:** none were checked for beyond the filings' own per-share comparisons, which are internally consistent; the filings state no split.
- **Quarterly DB rows are not used.** `quarterly_wide` GAAP EPS for TENB is tiny or negative (e.g. Q2'26 `eps_diluted` 0.03 against non-GAAP $0.51). The guided metrics are non-GAAP, so the guided-vs-actual table quotes the company's own releases only.
- **Two filings, one year, one week (FY25).** 2025-02-05 (ex-Vulcan) and 2025-02-07 (incl. Vulcan) both carry full guides. In `data/TENB.csv` the 02-07 rows are scored against 02-05, so Q1'25 and FY25 EPS, op income, net income and uFCF read as `cut` although the cause is the acquisition. The 02-07 filing reports no results, so its `vs_prior_guide` is `not_stated`.
- **2025-01-06 has no forward numbers** (CEO passing; one-sentence affirmation). It has no CSV rows.
- **CCB, 2026-02-04:** one CSV row, `withdrawn`, low/high blank. The *"in line with current consensus"* wording gives no number.
- **Share-count rows** (`other:diluted_weighted_avg_shares`) are mechanically labelled raised/cut by midpoint. A falling count is not a cut in the outlook.
- **Early-window outcome:** the 2023-11-01 filing reports Q3'23, but the Q3'23 guide predates the window, so its `vs_prior_guide` is `not_stated`.
- **Q3 2026 shares:** the guide (2026-07-29) was 118.0 million diluted weighted-average shares; the 2026-10-28 release prints GAAP diluted shares of 115,970 thousand and states no non-GAAP count for the quarter. The Q4 and FY26 guides carry 114.0M and 115.5M. Share-count drop reflects the buybacks above.
- **Not commented on by the releases:** the May 21, 2026 investor day outputs (see Catalyst).

_Model log: claude-sonnet-5-5 amended 2026-10-28_
