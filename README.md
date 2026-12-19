# Workbook reconciliation · Aleph

**Find the mismatch behind a perfect workbook total.** An implementation partner can compare each department with the source ledger before asking the controller to sign off.

[Open the interactive concept](https://shalaka003.github.io/aleph-mapping-check/) · [One-page proposal](brief.pdf) · [Product reference](https://www.getaleph.com/integrations)

![Interactive preview of Workbook reconciliation](preview.png)

## Try both paths

Start in **Forecast · Department mapping**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Check workbook total | The total matches. Department ownership still needs a line-by-line reconciliation. |
| Trace mappings | An $800 line landed in Operations instead of Sales. Restore its source mapping and rerun both checks. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

A $4,000 overstatement in one department can cancel a $4,000 shortfall in another. Freeze the period, currency and source version. Send only unmatched account IDs to the implementation partner, rerun the sync and reconcile each cost center.

## Pilot and rollback

**Primary measure** · Unresolved department variances at handoff

Rehearse two monthly closes. Track reconciled account and period pairs per expected pair, plus hours to sign-off. Require the controller to verify a sample against source records. Restore the prior mapping if a previously balanced department changes unexpectedly.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Aleph. No production connections, transactions or live writes.
