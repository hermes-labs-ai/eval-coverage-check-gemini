---
name: eval-coverage-check
description: Check evaluation coverage and missing scores from aggregate receipts. Explain an Inspect AI regression hidden by unchanged accuracy and help a reviewer replay the comparison with synthetic cases.
---

# Check evaluation coverage

Start with the user's decision and the receipt for the relevant run or comparison. Ask for an aggregate receipt when one is missing. Have the user run the checker locally. Use only aggregate fields they choose to share. Keep raw evaluation files, prompts, responses, case IDs, credentials, and `details` outside the conversation. A receipt includes metadata and hashes. The user can omit those before sharing.

## Produce a receipt locally

The extension provides this workflow. Install the separately released checker in a dedicated Python 3.10+ environment with `python -m pip install eval-coverage-check==0.4.2`. For native Inspect `.eval` files, use Python 3.11+ and run `python -m pip install 'eval-coverage-check[inspect]==0.4.2'` in a separate environment.

Choose the command that matches the input. Use an independently saved roster of intended IDs and epochs for Inspect logs. Choose one attempt per file and name the exact scorer key. Keep the original plan if you rerun missing cases.

```sh
eval-coverage-check audit run.json
eval-coverage-check inspect run.eval planned.json match
eval-coverage-check pair --fail-on-regression before.json after.json planned.json match
```

For JSON exports from Inspect, use full logs exported locally with `inspect log dump`. The base package handles those exports and avoids the optional Inspect reader. The names above are examples. Ask the user to substitute their own paths and scorer when needed.

## After rescoring an Inspect log

If the checker reports a repeated scorer name, stop. A key such as `match` can mix grades from different scoring passes. A suffix such as `match1` may appear on only some cases. Do not combine keys or infer which pass a grade came from. Exit `2` gives no receipt to interpret or replay.

Keep the original log and plan. Ask the user to give each scorer a distinct name or score a separate copy with one scorer. Then rerun the check against the original roster.

## Read the result

- For a single run, compare `planned_cases` with `score_without_error_cases`. Separate missing records, missing scorer results, and scored records with errors. An error-free score can be a scored failure. The run's success status and its record count cannot establish scored coverage.
- For a comparison, report how many planned cases have two comparable labels. Report `ci` (correct to incorrect) and `ic` (incorrect to correct) separately. Equal accuracy can hide both changes. Exclude missing and withheld cases from paired conclusions. Ask whether task, dataset, and scorer were equivalent before attributing a change to the model.
- Exit `0` means complete evidence for the selected check. A pair can exit `0` with `ci` changes when `--fail-on-regression` is omitted. Exit `1` means incomplete or held evidence. Exit `2` means there is no supported receipt. Exit `3` means complete evidence with at least one `ci` change and `--fail-on-regression` enabled. A coverage pass cannot decide the quality threshold for the release.

Report a denominator, the observed gap or change, the limits of the evidence, and one next check. When the plan or scorer is unverified, qualify the result.

## Prepare a synthetic replay when requested

If the user wants someone else to reproduce a coverage gap, first explain what the counts establish. For a single run, offer a compact JSON object they can inspect and paste into **Edit counts or replay a GitHub report** in the [browser editor](https://hermes-labs-ai.github.io/eval-coverage-check-action/#replay). Never open a data-bearing URL, upload data or post a report. Remind them that counts may be sensitive and visible to anyone with a generated link. The editor can generate a synthetic GitHub workflow.

- Use only complete aggregate evidence. Ask about missing fields instead of inferring them from a percentage. For a single side of a comparison, name the side. Its counts cannot reproduce paired changes.
- Take only nonzero integers from the ten `states` fields (`pass`, `fail`, `scored`, `explicit_unscored`, `no_scorer_result`, `error_with_score`, `error_with_unscored`, `error_without_score`, `missing_record`, `ambiguous_record`). They must sum to `planned_cases` between 1 and 10,000. Preserve nonzero `unknown_records`, `duplicate_identities` and `duplicate_extra_records` from `anomalies` separately. Reject negative, malformed or inconsistent counts. Keep `run_status` only for `cancelled`, `started` or `error`. Omit `success` or `not_supplied`. If another status appears, stop and check the receipt.
- Flatten only those values. Never include hashes, identifiers, filenames, messages, logs or arbitrary fields. For example, a successful run with two planned cases, one pass, one missing record and no anomalies gives `{"pass":1,"missing_record":1}`. Have the reviewer compare the synthetic result with the reported counts before using it. A replay cannot verify the original run.

## Compare two runs with unchanged accuracy

When the user wants a paired replay, keep both exports and the planned roster outside chat. Ask the user to run this locally with checker 0.4.2, using their own file paths and scorer in place of `match`. Verify which run came first. Use the same planned cases, typed IDs and epochs for both runs. Never rebuild the plan from the overlap.

```sh
eval-coverage-check pair --markdown --fail-on-regression -- before.json after.json planned.json match
```

Review the note locally before sharing. It includes a link with counts and the hold decision. Anyone with the link can read them. Opening the link visits GitHub Pages and may leave the counts in browser history. Never open it automatically. Do not ask for the files or a link. Avoid inventing counts or constructing a link from partial evidence.

For example, two correct-to-incorrect and two incorrect-to-correct changes would cancel in the headline score. Report both directions. A held comparison cannot establish that regressions are absent. A synthetic replay checks the arithmetic and keeps the hold decision. It cannot verify the source labels, explain missing scores or reproduce the model run.

See the [checker documentation](https://github.com/hermes-labs-ai/eval-coverage-check#readme) for the receipt contract and reproducible examples.
