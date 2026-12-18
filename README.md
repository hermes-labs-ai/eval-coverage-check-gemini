# Eval Coverage Check for Gemini CLI

Explain missing scores and case-level regressions from an aggregate evaluation receipt. Two runs can report equal accuracy even when some cases improve and others regress. This skill helps you state how many planned cases were scored, what changed, and what the receipt leaves open.

**[Try a missing score in the browser](https://hermes-labs-ai.github.io/eval-coverage-check-action/#counts=%7B%22pass%22%3A1%2C%22missing_record%22%3A1%7D)** before installing anything. One of two cases has a score. Edit the counts to `{"pass":1,"fail":1}` and run again. Both now have scores, even though the second answer is wrong.

## Did unchanged accuracy hide a regression?

[Try two runs at 50% accuracy](https://hermes-labs-ai.github.io/eval-coverage-check/#pair=%7B%22ci%22%3A1%2C%22ic%22%3A1%7D). Choose **Run synthetic comparison**. Of two planned cases, one improved and one regressed. Change improvements to zero and run again. You should see one regression in one planned case. **Download review note** saves a new example you can share separately from the original evidence.

## Install

```sh
gemini extensions install https://github.com/hermes-labs-ai/eval-coverage-check-gemini
gemini skills list
```

The extension installs one on-demand skill. The [Eval Coverage Check](https://github.com/hermes-labs-ai/eval-coverage-check) checker runs separately in your terminal and produces receipts locally. The extension adds no hooks, shell scripts, or MCP servers. Keep raw logs and per-case details outside your Gemini conversation. Share only the receipt fields you intend to discuss.

Preview the skill on the default branch without installing the extension.

```sh
gh skill preview hermes-labs-ai/eval-coverage-check-gemini eval-coverage-check
```

## Try a missing-score example

Use Python 3.10+ in a fresh environment. The synthetic input below uses integer `1` and string `"1"` as two distinct case IDs.

```sh
python -m pip install eval-coverage-check==0.4.2
cat > run.json <<'JSON'
{
  "schema_version": 1,
  "run": {"id": "demo", "attempt": "1", "scorer": "answer", "status": "success"},
  "planned": [{"id": 1, "epoch": 1}, {"id": "1", "epoch": 1}],
  "records": [{"id": 1, "epoch": 1, "outcome": "pass", "error": false}]
}
JSON
eval-coverage-check audit run.json
```

The checker returns `status: incomplete` and exits 1. Ask Gemini CLI to interpret these aggregate fields.

> Use the Eval Coverage Check skill. My synthetic run reported success. The receipt has `planned_cases: 2`, `score_without_error_cases: 1`, `status: incomplete`, and one missing record. What can I claim, and what should I check next?

The evidence shows one scored case out of two. Compare the saved plan with the exported records to see whether the second case was skipped or dropped during export.

## Give a reviewer a reproducible example

Try asking Gemini after a single-run check.

> Prepare a synthetic replay for a reviewer. My successful run planned two cases. The full state counts are one pass and one missing record. All other states and anomaly counts are zero. Leave the original identifiers out.

The expected counts are `{"pass":1,"missing_record":1}`. Paste just that object into **Edit counts or replay a GitHub report** in the [replay editor](https://hermes-labs-ai.github.io/eval-coverage-check-action/#replay) and select **Run these counts**. The result offers a browser link and a [GitHub Actions workflow](https://github.com/marketplace/actions/eval-coverage-check) that recreate the gap with synthetic cases. Readers can edit their own copy. Share only counts you can disclose. Anyone with the link can read them.

## Review an Inspect AI regression

**After rescoring an Inspect log**, a key such as `match` can contain grades from different scoring passes. A later grade may appear as `match1` on only some cases. Checker 0.4.2 rejects ambiguous keys with exit 2 and produces no receipt. Keep the original log and roster. Use distinct scorer names or score a separate copy with a single scorer before comparing runs.

For two full Inspect JSON exports, run the checker locally. Use your saved plan of case IDs and epochs, the baseline first and your exact scorer key in place of `match`.

```sh
eval-coverage-check pair --markdown --fail-on-regression -- before.json after.json planned.json match
```

When the checker produces a receipt, the command prints a review note. Exit 3 flags a regression in a complete comparison. Exit 1 means incomplete or held evidence. Check the counts before sending anyone the note. Its link carries counts and the hold decision, which may remain in browser history. The synthetic cases reproduce the totals without exposing prompts or answers.

Try asking the skill with just the aggregate fields.

> Both runs scored 50%. Two of two cases were comparable, with ci=1 and ic=1. What changed and what should I check before release?

One previously correct case regressed. The other improved. Verify that both runs used the same task and scoring criteria before attributing the changes to the model.

See the [checker examples](https://github.com/hermes-labs-ai/eval-coverage-check#readme) for Inspect, Pydantic Evals, and paired comparisons. This extension has its own version and currently documents checker 0.4.2.
