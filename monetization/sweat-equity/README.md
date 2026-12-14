# William's work: what it's worth, the heavy discount, and the way forward with the LLC and grants

Written December 14, 2026 (agenda item 68), at William's request, for Peter and Rin to decide on a call. It closes the books on the first stretch of work (Oct 12 to Nov 19, 2026), proposes a deal for the work after it, and says what to do next about the tech LLC and the grants, which are laid out in full in [`../it-llc/`](../it-llc/README.md).

**This is planning, not legal or tax advice.** The membership percentages, the license fee and any hourly rate are for the owners to settle, and an attorney and the store's accountant put them on paper.

### How to read the charts

The same three colors as every chart in the repo ([full key](../README.md#how-to-read-the-charts)): yellow is the owners' companies, navy is outside parties, light blue is the owners themselves and the decisions for them.

## The short answer

| Question | Answer |
|---|---|
| **What's the work worth?** | About **94 hours** from Oct 12 to Nov 19, a floor counted from commits only. At a plain **$40 an hour** that is **$3,760** |
| **What was billed?** | **$470**, a one-time family price (William had said it would not pass $500). That is about **$5 an hour**, an **87.5% discount**; **$3,290** of the value is given |
| **Is anything new owed since Nov 19?** | **No hours in the record.** No commit reached `main` after Nov 17 and Peter's branch stops on Nov 19; December has only the billing itself. If new work starts, it goes in a time log from the day it starts ([section 3](#3-the-deal-proposed-for-peter-and-rin)) |
| **What does William want instead of more pay?** | **Part ownership in the tech LLC**, in writing, with the work so far counted toward it |
| **What should the owners do about the LLC?** | Settle the percentages on a call, then file in Ouachita Parish ($25 to reserve the name, $125 to file), sign the IP assignment and the license to the store, and claim the free Cloudflare credits. The big state credits wait for salaries ([section 4](#4-the-llc-and-the-grants-from-here)) |

```mermaid
flowchart LR
  W["William's work<br/>about 94 hours"]:::you --> V["Value at $40 an hour<br/>$3,760"]:::local
  V --> B["Billed to the store<br/>$470, family price"]:::local
  V --> G["Given away<br/>$3,290 (87.5%)"]:::you
  G -.->|"counted as William's<br/>share of the tech LLC"| L["The tech LLC<br/>Peter, Rin, William"]:::local
  L -->|"license, $1 a year"| S["Goin' Postal Forsythe"]:::local
  L -.-> F["Cloudflare credits,<br/>SBIR, credits and loans"]:::cloud
  classDef local fill:#f2b705,stroke:#3b2c00,color:#3b2c00
  classDef cloud fill:#0f1d3a,stroke:#0f1d3a,color:#ffffff
  classDef you fill:#e8f1fb,stroke:#1d4ed8,color:#17202d
```

## 1. What the first stretch was worth

Hours are estimates from the git history (William's 285 commits and Claude's 47, Oct 12 to Nov 19, 2026), each day taken from its first to its last commit with obvious gaps cut. Peter's own 26 commits are not counted. Calls, texts, research and planning that ended in no commit are not counted either, so **94 hours is a floor**.

| Work | Hours | At $40 an hour |
|---|---:|---:|
| Store website, ordering, Stripe and POS | 15 | $600 |
| PeterShip core: rates, labels, print queue, counter pages | 16 | $640 |
| Marketplace connectors, landing page, public API | 9 | $360 |
| Physical mailbox register and macros | 12 | $480 |
| Business plans and research (50 states, LLC, funding, cash, resale) | 18 | $720 |
| Banner and design | 5 | $200 |
| Mailboxes rounds 1 and 2, virtual mail, merging Peter's work, docs | 19 | $760 |
| **Total** | **94** | **$3,760** |
| Family and friends discount | | **-$3,290** |
| **Billed** | | **$470** |

For scale, William built [votemarkbooth.com](https://votemarkbooth.com) for family, Mark Booth's election campaign, for **$400**, and Mark won. A one-site campaign build is the closest private comparison, and $470 bought the store a website, a shipping system, a mailbox register and 14 languages.

See it yourself: **[votemarkbooth.com](https://votemarkbooth.com)**.

## 2. What the rest of the market charges

| Alternative | What a store pays |
|---|---|
| PostalMate | $85 to $125 a month, about $1,020 to $1,500 a year, plus about $295 to start |
| ShipRite | about $1,000 for the license, $3,200 to $5,700 of hardware, support from year two |
| PostalPoint | 10% of shipping profit, up to $100 a month |
| GP Rate Pro | unpublished; quoting only |

Sources and what each leaves out: [`shipping-client/for-other-stores/`](../../shipping-client/for-other-stores/README.md). At $470 for the work so far and $1 a year after, the store pays less for PeterShip than for one month of any of them.

## 3. The deal, proposed for Peter and Rin

William wants ownership, not more invoices. A good deal for the store, in four parts:

| # | Part | Proposal |
|---|---|---|
| 1 | **The past** | $470 paid and the other $3,290 forgiven. The forgiven value is written into the operating agreement as **William's contribution** to the tech LLC, so it counts toward his share rather than vanishing |
| 2 | **William's share** | Settled by the owners. Equal thirds is the simplest and is the plan's default in [`shipping-client/llc/`](../../shipping-client/llc/README.md). Another split is fine if it is written down. What matters is that it is on paper *before* the next large piece of work |
| 3 | **The store's license** | **$1 a year** until PeterShip earns from anyone else, then a figure the owners set each January. The store pays only the pass-through costs: carrier postage, Stripe fees, Cloudflare, texting. No setup fee, no per-label cut |
| 4 | **Work after Dec 14** | **No hourly bill** while the LLC is being formed and the share is agreed. **If no LLC and no signed share exist by March 1, 2027**, work from then on bills at **$20 an hour**, half the $40 rate, monthly from a time log. Work outside the roadmap (a new connector for a different store, for example) is billed the same way |

Peter and Rin's side of the bargain is small: agree the percentages, sign the papers, and keep the time log honest. William keeps the log in a private file, not in the repo.

## 4. The LLC and the grants, from here

Everything below is from the November 7 plan in [`../it-llc/`](../it-llc/README.md); read its sections 1 to 8 before spending anything. Dates and program rules in it are dated November 2026 and change often, so check each one before applying.

**The honest picture on money.** Nearly all the state money needs payroll (Louisiana's 25% Digital Media credit needs W-2 wages) or a federal award first (Arkansas's match). None of the three owners is on salary, so the **first real money is small**: Cloudflare's credits and free advice. The big credits wait for revenue to pay salaries.

| When | Step | Cost | Who |
|---|---|---:|---|
| **This week** | The call: percentages, manager, name, the table above | $0 | Peter, Rin, William |
| **By Dec 31** | Reserve the name (**PeterShip Technologies, LLC**, or plain PeterShip, LLC) | $25 | Peter |
| **January** | Attorney reviews the articles, operating agreement, IP assignment and the license to the store (drafts in [`shipping-client/llc/`](../../shipping-client/llc/README.md)); the franchise agreement goes with them, to check the clauses on other business and owner-built software | attorney's fee | Peter, with William |
| **January** | File in **Ouachita Parish** through geauxBIZ, name a registered agent, get the EIN, open a bank account | $125 to file, $35 a year after | Peter |
| **January** | Sign the IP assignment (dated after the LLC exists) and the license to Wholesome Postal | $0 | All three |
| **January** | Apply for the **$10,000 of Cloudflare credits** and book the free sessions: LSBDC, TBDC in Ruston, and LTTO for proposal help ($3,000 value) | $0 | William |
| **By March 4, 2027** | The **NSF pitch**, with free FAST help, if the owners want a first research grant. A USDA rural SBIR is the next one. AFWERX closes Jan 5, 2027, too soon to be worth rushing | $0 | William |
| **When salaries are real (about $100,000 a year)** | Elect S-corporation treatment so the salaries earn Louisiana's 25% credit and the federal payroll offset | accountant | Peter, with the accountant |
| **Only if a federal grant is won, or investors appear** | An Arkansas sister company with a real Lake Village office, to take Arkansas's match | later | all three |

The store's own funding (the second stockroom, the resale business) is a separate thread in [`../funding/`](../funding/README.md) and issue [#28](https://github.com/wbp318/goin-postal-forsythe/issues/28).

## Decisions for Peter and Rin

1. **The call:** when this week, and who brings what (the franchise agreement, the store's accountant's number).
2. **William's share:** equal thirds, or another split, and whether the forgiven $3,290 is written in as his contribution.
3. **The license fee:** $1 a year until PeterShip earns elsewhere, or a real figure from the start.
4. **The fallback date:** if no LLC and no signed share exist by March 1, 2027, work bills at $20 an hour. Agree, change the date, or change the rate.
5. **The name and the manager:** PeterShip Technologies, LLC or plain PeterShip, LLC; Peter as manager with the three big decisions needing all members, as the draft has it.
6. **Which first funding moves:** Cloudflare credits and the free sessions now, the NSF pitch by March 4, 2027, nothing that needs payroll yet.

## Could not confirm

- The hours are commit-based estimates, not a timesheet, and miss anything that ended in no commit.
- Whether the $470 has been paid.
- The owners' wishes on the split, and what the franchise agreement says about owner-built software.
- Every funding date and rule is from the November 7, 2026 plan and needs a fresh check before anyone applies.

## Sources

The hours come from this repo's git history. The market prices, the LLC steps and the funding programs, with their sources, are in [`shipping-client/for-other-stores/`](../../shipping-client/for-other-stores/README.md), [`shipping-client/llc/`](../../shipping-client/llc/README.md) and [`../it-llc/`](../it-llc/README.md).
