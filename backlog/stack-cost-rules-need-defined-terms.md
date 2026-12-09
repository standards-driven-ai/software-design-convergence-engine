---
backlog_item_uuid: de966566-bd27-4446-ae4c-f82d78d1094e
backlog_item_slug: stack-cost-rules-need-defined-terms
title: "Define the terms the stack cost rules and the budget test rest on"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The next stack selection runs, or the first layer standard is written"
concerns: [standards-packages, sourcing]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Define the terms the stack cost rules and the budget test rest on

## What

The cost rules and the budget test use terms nobody has defined, and apply a whole-product ceiling where only a layer is in view. Six kinks, all in how a stack's cost is judged, so they change together: the run-cost ceiling used as a per-layer filter; "idle" undefined; "free" undefined; the paid-over-free rule when every option is paid; currency; and tests counted as passed on unverified figures. Category: gap.

## Why It Matters

**The known gap meanwhile:** each session settles these terms its own way, so the same stack passes the budget for one session and is unresolved for another, and the cost rule meant to stop a paid option chosen by default cannot be applied consistently.

1. **The ceiling as a per-layer filter.** The filters exclude an option that fails "the run-cost ceiling", but the ceiling is a sum over the product. A layer alone can only fail it when that one option exceeds the whole ceiling, and the provider layer has no cost of its own to filter. In both independent runs on a regulated API the filters excluded nothing on cost; all the cost work happened in the budget test. The review at selection asks its cost question per layer too, with no rule for dividing the ceiling among layers. The budget test sums "every layer's cost", so costs forced by needs no layer covers (networking, security and compliance tooling, a provider support plan, a key service) are left out as written; one run counted them and one noted they would strictly be excluded.
2. **"Idle" is undefined.** Software Product's targets file defines the `idle` amount as "the cost with no use at all" ({record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"} § Shape, `run_cost_ceiling`, in the Software Product engine), but not at what data held. *Where readers split:* both runs on a steady, always-on API priced idle as the fixed minimum (about 94% of the "now" cost in one) and both flagged that the method does not say whether idle means that or "no traffic"; the reviewer at selection read it as data-dependent: for the field mobile app, whose photos are kept seven years, and the analytics tool holding 3 TB now and 10 TB at the growth target, it could not answer the idle question because storage grows every month and dominates the idle cost. Even where a warehouse makes "no charges during idle periods" (*Amazon Redshift Pricing*, Amazon Web Services, https://aws.amazon.com/redshift/pricing/, read 2026-12-09), whether its stored data is billed while idle is **unverified** here; the storage section of the same page would settle it.
3. **"Free" is undefined.** *Where readers split:* licence-free software run by the group (an observability stack, a CI server, a secrets store) is "the free option" to one run and, to the other, paid compute plus operations work. A free plan can stop being free at a load the brief states: for the small public web app, a growth burst of 30 requests a second for an hour is 108,000 requests, above a free plan's 100,000 requests a day if all reach the function, while static-asset requests are "free and unlimited" and the paid plan carries "a minimum charge of $5 USD per month for an account", above an idle ceiling of 0.00 (*Pricing*, Cloudflare Workers documentation, Cloudflare, https://developers.cloudflare.com/workers/platform/pricing/, read 2026-12-09). A free plan can fail a target: "Free projects are paused after 1 week of inactivity" (*Supabase Pricing*, Supabase, https://supabase.com/pricing, read 2026-12-09), against a 99% availability target for a mostly idle demo. A free plan may also restrict the use: whether one host's free plan is for personal, non-commercial use only is **unverified**; neither its plan page nor its fair-use page read on 2026-12-09 says so, and reading the host's terms of service would settle it.
4. **Every option paid.** For a `long-term` regulated API every option at every layer was paid, so rule 1 ("never a paid option over a free one" without recorded value) did not apply, and nothing ordered the paid options. Where a free option did exist, the value that justifies the paid one must be "meaningful to the group ... from the group's perspective", yet no input asks the group what it values; both runs wrote the value themselves.
5. **Currency.** The ceiling carries its own currency (an ISO 4217 code in the targets file); provider prices came in another. The conversion rate is itself a figure, and the method says nothing on its source or date: one run assumed a rate and marked it unverified, the other said the result held "at any rate near parity".
6. **Tests on unverified figures.** `guideline:stack-selection` § Cost, rule 2 requires each figure cited or marked unverified, but not whether a budget test resting on unverified figures counts as passed, or whether the recommendation may go to the review or the member before they are read. *Where readers split:* one run said its budget was "within the ceiling at every load"; the other, with a 2x margin, said it "cannot be called passed" until each figure was read. Some figures cannot be estimated at all from the inputs: a scan-priced query engine bills "$5 per TB" with "a 10 MB minimum per query" (*Amazon Athena Pricing*, Amazon Web Services, https://aws.amazon.com/athena/pricing/, read 2026-12-09), and no brief states bytes scanned per query.

Also unsettled: when the budget test fails across layers, whether the session returns to a layer and takes its next option, or puts the cheapest relaxation to the member as for a layer where nothing passes; and what "cheapest" is measured in.

## Context to Resume

- **Where the rules live:** on `main`, `guideline:stack-selection` § Cost (rules 1 and 2), § The Layered Evaluation (rule 3: filters and the cheapest relaxation) and § Three Tests Across Layers (test 1, budget). Pull request #2 (branch `records/guidelines-to-patterns`), not merged when this item was written, keeps § Cost in the guideline and moves the filters and tests into {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"}, steps 2, 4 and 6.1; the review's cost question is {record_kind: pattern, record_uuid: b3d96ee8-d98a-4992-9b77-698528135050, record_title: "The Review at Selection"} step 3, question 2.
- **The ceiling's shape is Software Product's:** {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"} in the Software Product engine. A change to what `idle` means there is made in that repository, and this item points to it rather than restating it.
- **Proposed definitions and rules:**
  - *Per-layer filter:* an option is excluded on cost only when its own fixed minimum exceeds the idle ceiling, or its own cost at a stated load exceeds that load's ceiling; everything else is judged in the budget test. The review at selection asks its cost question of the whole stack, not per layer.
  - *Budget:* the sum covers every cost the stack forces, including needs no layer covers, each listed against the need.
  - *Idle:* the cost with no requests, at the data held at each stated load (idle at "now", idle at the growth target), so growing storage is tested.
  - *Free:* no charge at every stated load and when idle, under terms that permit the product's use; licence-free software the group runs counts with the cost of what it runs on and is compared as a paid option.
  - *Every option paid:* rule 1 does not apply; paid options are ordered by the layer standard, or the interim order (`backlog:interim-order-where-no-layer-standard-decides`). Where a free option passed the filters and was set aside, the value recorded names the input it serves (a target, a constraint, a role's knowledge), so it is the group's stated value and not the session's.
  - *Currency:* figures are compared in the ceiling's currency; the rate is cited to its source with the date read, like any figure.
  - *Unverified figures:* a test resting on an unverified figure is "unresolved", not passed, unless it still passes with every unverified figure doubled; the figures that decide a test are read before the recommendation is put to the member.
- **Open:** whether the 2x margin is the right factor; who answers what the group values when the member cannot.

## Intended Shape

- **Defined target:** `guideline:stack-selection` § Cost defines idle, free and the currency rule, and states the unverified-figure rule; the filter step and the budget test (`guideline:stack-selection` § The Layered Evaluation and § Three Tests Across Layers on `main`; {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} steps 2 and 6.1 after pull request #2 (branch `records/guidelines-to-patterns`) merges) apply the per-layer and whole-product rules; the review's cost question reads the whole stack. A Decision records the definitions, since they change how `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Decision's cost rule is applied.
- **Done when** two sessions given the same stack and figures reach the same budget outcome at every load, idle included.
- **Trigger that reopens it:** the next stack selection, or the first layer standard, whichever comes first, since a layer standard's order of preference rests on these terms.
