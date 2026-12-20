[日本語](./README.md)

# RonaFine v0.1.2 — Multi-Agent Coordination Benchmark Raw Evidence

This repository publishes primary benchmark evidence (aggregated logs and official verifier outputs) for **RonaFine** (Patent Pending: Japan Patent Application No. 2026-308793), a multi-agent coordination harness ("The Magic Harness") developed by **RONA**.

## Tested Version & Scope

* **Tested Version**: `RonaFine v0.1.2` (Core Control Engine Verification Build / Patent Filing Baseline)
* **Note**: All data in this repository are primary measurement results from `v0.1.2`. The upcoming closed-beta release (`v0.8` planned) builds upon this verified core control logic with production authentication and security hardening. Future benchmark runs on newer versions will be appended to this repository.

## Benchmark Environment & Conditions

* **Benchmark**: [Bespoke Labs Multi Agent Coordination Bench (MAC Bench)](https://github.com/bespokelabsai/multi-agent-coordination-bench)
* **Task**: Dubai ATC (`dxb-atc-live` — 2-agent live air traffic control coordination task)
* **Execution Harness**: Harbor / `multi-agent-harness` (`multi-agent-harness-team`)
* **Model**: `gemini-4-argon-high` (2-agent team)
* **Budget Cap**: `$55.00` per trial
* **Timeout Limit**: `16,200s` (4.5 hours)
* **Test Date**: November 21–22, 2026 (JSON timestamps are recorded in UTC `2026-11-21`)
* **Execution Mode**: Executed **serially** (one trial at a time on the same day) to prevent upstream API rate-limit interference:
  * `with_ronafine`: UTC `2026-11-21 10:34:04` – `14:45:27`
  * `baseline`: UTC `2026-11-21 18:08:44` – `20:15:07`

## Results Summary (Baseline vs. With RonaFine)

| Metric | Baseline (Without RonaFine) | With RonaFine (v0.1.2) | Comparison / Notes |
| :--- | :--- | :--- | :--- |
| **Termination Status** | Halted at budget cap (`$55.00`) | Completed full runtime within budget | `stopped_short`: `true` → `false` |
| **Final Score (Reward / Grade)** | `0.0000` | **`0.130028`** | No premature halt; valid final score |
| **Runtime (Start to Finish)** | `2h 06m 23s` | **`4h 11m 23s`** | ~2x effective operating duration |
| **Total API Cost (USD)** | `$55.07` | **`$36.06`** | **~34.5% cost reduction** within budget |
| **Total Input Tokens** | ~`161.6M` (`161,615,682`) | ~`159.7M` (`159,698,881`) | Comparable total input volume |
| **Uncached Input Tokens** | ~`44.87M` (`44,873,614`) | **~`4.43M`** (`4,425,395`) | **~10.1x reduction** in uncached input |
| **Prompt Cache Read Ratio** | `72.2%` (`116,742,068`) | **`97.2%`** (`155,273,486`) | High prompt cache hit rate sustained |
| **Inference Requests** | `1,484` | `2,077` | ~1.4x more inference calls under budget |
| **HTTP 429 Errors (Agent-Exposed)** | `10` | **`0`** | Zero HTTP 429 errors reaching agents |
| **Completed Flights (Dep + Arr)** | `66 / 379` (55 dep, 11 arr) | **`183 / 379`** (119 dep, 64 arr) | **~2.77x throughput** (`crashed`: `0` in both) |
| **Total Simulator API Calls** | `51,030` | **`117,162`** | ~2.3x total ATC control actions |
| **Inter-Agent Messaging (Broadcast / Direct)** | `25` broadcast / `10` direct | **`1`** broadcast / **`34`** direct | Shift from broadcast spam to targeted coordination |

## Repository Structure

This repository contains unmodified official aggregation files and verifier outputs to enable independent verification of all reported metrics.

```
.
├── baseline/                  # Without RonaFine (Control)
│   ├── result.json            # Official Harbor job summary
│   ├── metrics.json           # Official MAC Bench coordination metrics (scripts/metrics.py)
│   ├── proxy-usage.json       # Aggregated token usage and USD cost report
│   ├── verifier/
│   │   ├── details.json       # Detailed verifier breakdown (flights, safety, sectors, etc.)
│   │   └── test-stdout.txt    # Official verifier stdout summary
│   └── marks/                 # Intermediate checkpoint outputs (m30, h01, h02, end)
└── with_ronafine/             # With RonaFine v0.1.2
    ├── result.json            # Official Harbor job summary
    ├── metrics.json           # Official MAC Bench coordination metrics (scripts/metrics.py)
    ├── proxy-usage.json       # Aggregated token usage and USD cost report
    ├── verifier/
    │   ├── details.json       # Detailed verifier breakdown (flights, safety, sectors, etc.)
    │   └── test-stdout.txt    # Official verifier stdout summary
    └── marks/                 # Intermediate checkpoint outputs (m30, h01, h02, h03, h04, end)
```

## Technical Notes for Data Verification

To ensure full transparency, all official outputs are published as raw data without filtering or post-processing. Please note the following technical details when inspecting the files:

1. **About `AgentTimeoutError` in `with_ronafine/result.json`**
   * `with_ronafine/result.json` records `"n_errored_trials": 1` and `"AgentTimeoutError"`. This does not indicate a crash; rather, in this live-monitoring task, the agents operated continuously within the `$55.00` budget until reaching the harness runtime limit (4h 11m), which Harbor logs as a timeout termination.
   * The official verifier output (`with_ronafine/verifier/details.json`) confirms `"stopped_short": false`, `"phase": "running"`, and `"error": null`, yielding the valid final score of `0.130028`. In contrast, `baseline` exhausted its budget prematurely (`"stopped_short": true`, `"grade": 0.0`).

2. **About HTTP `400` Responses and `stream_error` in `metrics.json`**
   * `proxy_outcomes` in `metrics.json` records HTTP `400` responses (Baseline: `565` / With RonaFine: `989`) and `stream_error: 1`. These occur frequently in the benchmark environment and upstream API even without RonaFine (as seen in Baseline), and are published unmodified for transparency.

3. **Checkpoint Count Difference in `marks/`**
   * Because `baseline/` halted at ~2h 06m upon hitting the budget cap, its intermediate checkpoints end at `h02` (`m30`, `h01`, `h02`, `end`). `with_ronafine/` ran for 4h 11m and includes all checkpoints through `h04`.

4. **Excluded Proprietary Data**
   * Internal runtime logs, raw agent interaction transcripts, and RonaFine source code are not included in this repository.

## Disclaimer & Attribution

* These benchmark results represent independent measurements conducted by **RONA** and do not imply endorsement, sponsorship, or official affiliation with Bespoke Labs (creators of MAC Bench) or any upstream model provider.
* The benchmark environment and harness are based on [Bespoke Labs Multi Agent Coordination Bench](https://github.com/bespokelabsai/multi-agent-coordination-bench) (Apache License 2.0).
* For detailed evaluation reports or enterprise PoC inquiries, please reach out via the contact form on the official RONA website.