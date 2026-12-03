# Experiment card (draft v0.1)

Status: draft, to be confirmed with the supervisor at the Thursday team meeting.

## Question

As Sliver adds jitter, encoder rotation and protocol switching, how much do the precision and recall of a flow-based ML detector drop?

## What changes

The six scenarios in the README: baseline, jitter only, encoder rotation only, multi-protocol only, jitter + encoder rotation, full evasion.

## What stays fixed

- The victim VM and its benign traffic scripts
- Capture length per session
- Sliver version (recorded when the lab is built)
- Features, model settings and random seeds

## What is measured

- Precision, recall, F1-score and confusion matrix, separately for each scenario
- A trivial baseline that always answers "C2", so the scores can be put in context
- A simple signature-rule baseline built from public Sliver indicators

## Two experiments

- **Experiment A (unprepared defender):** train on baseline traffic only, test on every scenario.
- **Experiment B (prepared defender):** train on a mix of scenarios, test on capture sessions the model has not seen, and report results per scenario.

The proposal's evaluation (split by capture session, metrics per scenario) matches Experiment B. Experiment A is an addition to confirm with the supervisor.

## What one row of data is

- Option 1: one connection (one Zeek `conn.log` record).
- Option 2: all connections between the same two machines in a fixed window (for example 5 to 10 minutes).

Timing features such as the gaps between connections need Option 2, because a single connection has no gap to measure. Decision: to be confirmed.

## Rules to avoid fake results

- Split by capture session, never by individual flow.
- Fit every encoder and scaler on the training data only.
- Report results with and without JA3/JA3S, and with timing features only.
- Record the Sliver version and every scenario setting in the lab diary (`lab/lab_diary.md`).

## Decisions to confirm with the supervisor

1. Run Experiment A as well as Experiment B?
2. What is one row of data (single connection, or a window per machine pair)?
3. How does the monitor see the traffic (monitor VM as router, or a VirtualBox NIC trace)?
4. Where does benign traffic come from while the lab has no internet (local services, or separate benign captures taken with no implant running)?
