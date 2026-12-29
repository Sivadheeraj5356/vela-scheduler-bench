# Vela Scheduler Bench

Evaluate scheduling agents against a deterministic verifier and two reference policies.

[Launch interactive demo](https://vela-scheduler-bench.sivadheeraj5356.workers.dev/) · [First steps](#first-steps) · [Contributing](#contributing)

## First steps

### Establish reference scores

Run `python scheduler_bench.py run --agent greedy` and `python scheduler_bench.py run --agent oracle` on the same tasks.

### Check new constraints

Run `python scheduler_bench.py test`. Include a feasible schedule and a negative example for every new rule.

## Scenarios

Six pinned scenarios over the week of Mon 2026-11-02 (US DST just ended, so
PST = UTC-8 - the week timezone bugs love):

| Scenario | What it tests |
| --- | --- |
| `pst-ist-intro` | 30-min intro across the classic PST/IST overlap problem |
| `panel-3tz` | 45-min panel, PST + EST + IST all required, one busy conflict |
| `london-ist-nofri` | hard constraint: never land on a Friday |
| `reschedule-pst-est` | the confirmed slot just got busy - find a new one |
| `cet-pst-morning` | 60 min with a soft preference (candidate mornings) |
| `optional-shadow` | optional attendee's conflict must not block the slot |

## Scoring

Staged 0-1 reward per scenario, written by the grader only:

- stage 1 (0.2): well-formed tz-aware ISO answer, correct duration
- stage 2 (0.6): every required participant inside a real availability
  window (converted through their IANA timezone), no busy conflicts, hard
  constraints respected - partial credit per participant
- stage 3 (0.2): soft preferences

## Run it

No dependencies, Python 3.10+:

```bash
python scheduler_bench.py run --agent greedy    # naive reference bar
python scheduler_bench.py run --agent oracle    # grid-search solver: must be 1.000
python scheduler_bench.py test                  # unittest suite
```

Browser demo: <https://vela-scheduler-bench.sivadheeraj5356.workers.dev/> - the same
grader ported to JavaScript, verified case-for-case against the Python
runner on all six scenarios.

Reference numbers:

- oracle: **1.000** - proves every shipped scenario is fully solvable
- greedy-naive: **0.550** - it reads the first participant's local window as
  UTC and loses exactly where timezone math matters, which is the point

To plug in a real agent, pass any callable `scenario -> {start_utc, end_utc}`
to `run()`. The grader does the rest.

## Publish the demo

Use `npx wrangler deploy --keep-vars` from an authorized Cloudflare account. The [deployment configuration](wrangler.jsonc) limits the published files to the interactive demo.

## Contributing

Include a minimal reproduction, expected behavior and the checks you ran. Use synthetic inputs and remove credentials from examples. For changes to the workflow above, show the result before and after the change.
