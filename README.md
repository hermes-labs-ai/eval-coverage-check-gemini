# Eval Coverage Check for Gemini CLI

Explain missing scores and case-level regressions from an aggregate evaluation receipt. Two runs can report equal accuracy even when some cases improve and others regress. This skill helps you state how many planned cases were scored, what changed, and what the receipt leaves open.

**[Try a missing score in the browser](https://hermes-labs-ai.github.io/eval-coverage-check-action/#counts=%7B%22pass%22%3A1%2C%22missing_record%22%3A1%7D)** before installing anything. One of two cases has a score. Edit the counts to `{"pass":1,"fail":1}` and run again. Both now have scores, even though the second answer is wrong.

## Install

```sh
gemini extensions install https://github.com/hermes-labs-ai/eval-coverage-check-gemini
gemini skills list
```

The extension installs one on-demand skill. The [Eval Coverage Check](https://github.com/hermes-labs-ai/eval-coverage-check) checker runs separately in your terminal and produces receipts locally. The extension adds no hooks, shell scripts, or MCP servers. Keep raw logs and per-case details outside your Gemini conversation. Share only the receipt fields you intend to discuss.

## Try a missing-score example

Use Python 3.10+ in a fresh environment. The synthetic input below uses integer `1` and string `"1"` as two distinct case IDs.

```sh
python -m pip install eval-coverage-check==0.3.0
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

See the [checker examples](https://github.com/hermes-labs-ai/eval-coverage-check#readme) for Inspect, Pydantic Evals, and paired comparisons. This extension has its own version and currently documents checker 0.3.0.
