---
name: eval-coverage-check
description: Interpret aggregate Eval Coverage Check receipts when an LLM evaluation passed with missing scores, two runs have equal accuracy, or a case-level regression may affect a release decision.
---

# Check evaluation coverage

Start with the user's decision and the receipt for the relevant run or comparison. Ask for an aggregate receipt when one is missing. Have the user run the checker locally. Use only aggregate fields they choose to share. Keep raw evaluation files, prompts, responses, case IDs, credentials, and `details` outside the conversation. A receipt includes metadata and hashes. The user can omit those before sharing.

## Produce a receipt locally

The extension provides this workflow. Install the separately released checker in a dedicated Python 3.10+ environment with `python -m pip install eval-coverage-check==0.3.0`. For native Inspect `.eval` files, use Python 3.11+ and run `python -m pip install 'eval-coverage-check[inspect]==0.3.0'` in a separate environment.

Choose the command that matches the input. Use an independently saved roster of intended IDs and epochs for Inspect logs. Choose one attempt per file and name the exact scorer key. Keep the original plan if you rerun missing cases.

```sh
eval-coverage-check audit run.json
eval-coverage-check inspect run.eval planned.json match
eval-coverage-check pair --fail-on-regression before.json after.json planned.json match
```

For JSON exports from Inspect, use full logs exported locally with `inspect log dump`. The base package handles those exports and avoids the optional Inspect reader. The names above are examples. Ask the user to substitute their own paths and scorer when needed.

## Read the result

- For a single run, compare `planned_cases` with `score_without_error_cases`. Separate missing records, missing scorer results, and scored records with errors. An error-free score can be a scored failure. The run's success status and its record count cannot establish scored coverage.
- For a comparison, report how many planned cases have two comparable labels. Report `ci` (correct to incorrect) and `ic` (incorrect to correct) separately. Equal accuracy can hide both changes. Exclude missing and withheld cases from paired conclusions. Ask whether task, dataset, and scorer were equivalent before attributing a change to the model.
- Exit `0` means complete evidence for the selected check. A pair can exit `0` with `ci` changes when `--fail-on-regression` is omitted. Exit `1` means incomplete or held evidence. Exit `2` means there is no supported receipt. Exit `3` means complete evidence with at least one `ci` change and `--fail-on-regression` enabled. A coverage pass cannot decide the quality threshold for the release.

Report a denominator, the observed gap or change, the limits of the evidence, and one next check. When the plan or scorer is unverified, qualify the result.

See the [checker documentation](https://github.com/hermes-labs-ai/eval-coverage-check#readme) for the receipt contract and reproducible examples.
