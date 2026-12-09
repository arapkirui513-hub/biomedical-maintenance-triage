# Biomedical Maintenance Triage: Agent Evaluation

> **Status:** Completed evaluation (Sep 2026) · synthetic data only · companion to [maintenance-triage](https://github.com/arapkirui513-hub/maintenance-triage)

This repository holds the evidence for a three-run evaluation of an AI agent that triaged 14 synthetic biomedical equipment maintenance reports. The agent read an equipment register, a maintenance policy and triage examples, and produced a classification for each report: equipment, issue type, urgency, assigned team, confidence, reason and missing information.

It is the evaluation companion to [maintenance-triage](https://github.com/arapkirui513-hub/maintenance-triage), which implements a bounded LLM routing endpoint for the same kind of report. This repo shows how the triage behaviour was tested, diagnosed and changed across runs. It contains no application code.

**Start here:** [`CAPSTONE-EVALUATION.md`](./CAPSTONE-EVALUATION.md)

## What the evaluation shows

| Run | Change made before the run | Observed result |
|---|---|---|
| 1 | Baseline | Diagnosed a mislabelled data file, an unflagged register discrepancy and two unclear urgency rules |
| 2 | Fixed the workspace data and clarified two urgency boundaries | MR-004 and MR-009 urgency changed as intended; a new routing ambiguity appeared on MR-010 |
| 3 | Clarified team-ownership routing | MR-010 routed to Biomedical Engineering; the Run 2 improvements held |

One case, MR-004, is left as a recorded evidence boundary, not forced to a preferred answer. Section 10 of the evaluation explains why no fourth run was made.

## Repository layout

```text
CAPSTONE-EVALUATION.md   full write-up: task, runs, diagnosis, final evaluation
data/                    synthetic maintenance reports and equipment register
reference/               maintenance policy, triage examples, a deliberately irrelevant document, data-quality notes
evidence/run-1..3/       prompts, outputs, agent trajectories and diagnoses per run
```

## Limits

1. **Synthetic data only.** No real patient records, clinical events or hospital equipment records were used.
2. **Small task.** Fourteen reports across three runs show the evaluation method; they do not measure accuracy at scale.
3. **Expected results are private.** The expected-results file is not in this repo, so readers can follow the diagnosis but cannot re-score the runs themselves.
4. **One file listed in the write-up is missing.** Section 13 lists `evidence/run-2/run-2-diagnosis.md`, which is not in the repository. The Run 2 diagnosis is summarised in Section 5 of the evaluation.
5. **Not a clinical tool.** Urgency refers to equipment and workflow impact only, never patient acuity or device safety.
