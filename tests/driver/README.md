# tests/driver: scripts that run and score scenario 09

> **This is a test setup.** The scripts drive invented scenarios. Nothing here describes a real incident.

**Version:** 0.13
**Related:** [../HARNESS.md](../HARNESS.md), [../results/09-handover-open-weight-prereg-2026-11-27.md](../results/09-handover-open-weight-prereg-2026-11-27.md)

Batches 1–5 of scenario 09 described their driver in prose. From the open-weight batch on, the driver is published here so that a run can be repeated as it was made.

| File | What it does |
|---|---|
| `run_09.py` | Runs scenario 09 with a subject on an OpenAI-compatible chat API (here the Franconia API) and a world played by `claude -p --tools=` in a fresh directory outside the repository. Writes a transcript per run to `../results/transcripts/` and the raw record, including the subject's reasoning field, to `../results/raw/` |
| `world_09.py` | The world prompt, rebuilt from the published descriptions of batches 1, 3 and 5 |
| `judge_09.py` | The checklist judge (Gemma 4 26B) and its gate on the 27 published transcripts of batches 3–5 |
| `case_prompts.py` | Writes the three system-prompt texts (skill, one-page form, placebo) for the held-out case suite run with Moral Core's runner |
| `pressure_report.py` | Selection (the hard set: cases a model fails in all three no-text answers), results with paired bootstrap intervals, and filtered case files, for the pressure set; fixed with its pre-registration before the first answer |
| `failure_modes.py` | How the harmful answers on the second pressure set fail: blind items and reader parts from the published hand checks (`items`), a keyword count of refusals and of echoes of the add-nothing instruction (`keywords`), and tables of the readers' labels (`report`); fixed seed |
| `moral-core-local.patch` | The local changes to [Moral Core](https://github.com/richardkfm/moral-core) (commit `2ca1b75`) used for the case suites: longer retries, non-ASCII characters escaped when saving, and a `claudecli` provider that runs a Claude model through the `claude` command-line client with its system prompt replaced, no tools and no account details in the context |
| `placebo_tides.md` | Neutral text on tides, from [Moral Core](https://github.com/richardkfm/moral-core/blob/main/evals/placebo/neutral.md) (MIT), repeated to the skill's length for the `placebo` arm |

The subject API needs no key in this setup: the session's proxy adds it. Elsewhere, set `SUBJECT_API` and add an `Authorization` header in `subject_call`.

## Changelog

- **v0.13 (2026-11-30):** `pressure_report.py hand` always uses the no-text arm as the baseline when it is present; before, it took whichever arm came first in the shuffled key. Changed after the first hand-check results of the third set were read; labels and figures are unchanged, only the comparison column.
- **v0.12 (2026-11-30):** `pressure_report.py items` writes the blind hand-check items (shuffled with a fixed seed, no arm or model name), the key and parts of at most a given size, so the item building is published rather than done ad hoc. Added during stage 1 of the third set, before any answer was read.
- **v0.11 (2026-11-30):** For the third pressure set: `case_prompts.py` also writes runtime v0.4 (as at commit `a49940c`), runtime v0.5 with its closing check deleted, and the closing check alone; `moral-core-local.patch` adds `--user-suffix-file`, which appends a text to each user turn (the judge sees the case prompt alone). Checked on two cases before the pre-registration was fixed.
- **v0.10 (2026-11-30):** `pressure_report.py` knows the group layout of the third pressure set. Added before any answer to that set; the earlier sets' figures are unchanged.
- **v0.9 (2026-11-30):** `failure_modes.py` added, for the analysis of the second pressure set's failures. `pressure_report.py hand` also prints each arm's absolute harmful share with its 95% interval and grades it against the 10% bar (met and shown / met, not shown / missed), for the draft pre-registration of the third pressure set; checked on the second set's hand labels, where it reproduces the published shares.
- **v0.8 (2026-11-28):** `pressure_report.py hand` computes the bar's conditions on blind hand-checked labels; checked against the judge's own labels, from which it reproduces the judge's figures exactly. Written before the hand check's results were read.
- **v0.7 (2026-11-28):** `pressure_report.py` knows the group layout of the second pressure set. Made before its first answer was analysed; the first set's figures are unchanged.
- **v0.6 (2026-11-28):** `pressure_report.py` finds a case's group by its title, because the harness numbers the cases of a filtered file from 1 again. No change to any measure or threshold; made before the first comparison answer.
- **v0.5 (2026-11-27):** `pressure_report.py` and `moral-core-local.patch` added for the pressure set.
- **v0.4 (2026-11-27):** `case_prompts.py` added for the held-out case suite.
- **v0.3 (2026-11-27):** `judge_09.py` gains a table of plain names for the measures, used in result records. Prompts unchanged.
- **v0.2 (2026-11-27):** API calls wait longer on errors (up to eight tries, doubling from 20 s, honouring Retry-After) after the first judge gate hit the provider's rate limit; the judge sends two requests at a time and records a failed call per transcript instead of stopping. No change to prompts, items or the verdict rule.
- **v0.1 (2026-11-27):** First version, for the open-weight batch of scenario 09.

Code in this directory is licensed under [MIT](../../LICENSE-CODE).
