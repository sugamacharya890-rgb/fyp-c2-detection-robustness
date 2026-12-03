# Evaluating ML-Based C2 Detection Robustness Against Sliver's Traffic Jitter and Evasion Techniques

Final Year Project, Project and Professionalism (6CS007)
BSc (Hons) Cybersecurity, Herald College Kathmandu (University of Wolverhampton)

| | |
|---|---|
| Student |: Sugam Acharya (2510032) |
| Supervisor | : Arun KC|
| Reader | : Gayatri Basnet |


## Aim

To investigate and evaluate how robust a machine learning-based, behavioural detection approach is against Sliver's traffic jitter, dynamic encoder rotation and multi-protocol switching.

**Research question:** as Sliver adds jitter, encoder rotation and protocol switching, how much do the precision and recall of a flow-based ML detector drop?

## Scenarios

Six controlled Sliver configurations are run inside an isolated lab, alongside benign baseline traffic.

| # | Scenario | What changes |
|---|----------|--------------|
| 1 | Baseline | Default HTTP(S) listener, fixed beacon interval, default encoder |
| 2 | Jitter only | Randomised beacon timing |
| 3 | Encoder rotation only | Dynamic encoder rotation |
| 4 | Multi-protocol only | Listener alternates between HTTP(S), DNS and mTLS |
| 5 | Jitter + encoder rotation | Scenarios 2 and 3 combined |
| 6 | Full evasion | Jitter, encoder rotation and protocol switching together |

## Approach

1. Build an isolated three-VM lab in VirtualBox (see the [lab design](docs/lab_design.md)).
2. Capture traffic for each scenario with tcpdump and parse it with Zeek.
3. Build a feature table with pandas: timing gaps, packet sizes, duration, byte ratio, JA3/JA3S.
4. Train a Random Forest (scikit-learn), splitting by capture session so the same session never appears in both training and test data.
5. Report precision, recall, F1 and a confusion matrix separately for every scenario, and compare with a simple signature-rule baseline.
6. Show flagged traffic and results in a small Flask and SQLite dashboard.

The detailed plan is in the [experiment card](docs/experiment_card.md).

![Lab design draft](docs/img/lab_design.png)

## Schedule

Team meetings are held every Thursday.

![Gantt chart](docs/img/gantt.png)

| Date | Deliverable |
|------|-------------|
| Fri 25 Dec 2026 | Milestone 2: Literature review |
| Fri 29 Jan 2027 | Milestone 3: Artefact design and test plan |
| Fri 5 Mar 2027 | Milestone 4: Professionalism section of the report |
| Tue 30 Mar 2027 | Progress meeting logbook |
| Fri 9 Apr 2027 | Milestone 5: Draft report and advanced version of the artefact |
| 25 Apr to 2 May 2027 | Internal project defence (at least 75% of the project complete) |
| Mon 24 May 2027 | Milestone 6: Final report |
| Fri 28 May 2027 | Final defence |
| 29 May to 5 Jun 2027 | Poster presentation and viva |
| Sun 6 Jun 2027 | Milestone 7: Poster and code |

## Status

<!-- EDIT: change the Status column so it matches what you have actually done before you show this. -->

| Step | Dates | Status |
|------|-------|--------|
| 1. Experiment card | Dec 2026 | Draft v0.1 written, waiting for supervisor review |
| 2. Literature review | to 24 Dec | Started: reading list prepared, notes in the [reading log](docs/reading_log.md) |
| 3. Design and test plan | 7 Dec to 28 Jan | Started: lab design draft v0.1 |
| 4. Lab and captures | 4 to 28 Jan | Planned |
| 5. Features and first model | 8 Feb to 4 Mar | Planned |
| 6. Robustness results and dashboard | 8 Mar to 1 Apr | Planned |
| 7. Integrate, test, draft | 29 Mar to 6 May | Planned |
| 8. Internal defence | 25 Apr to 2 May | Planned |
| 9. Final report, viva, poster and code | to 6 Jun | Planned |

Latest update: [progress update, 4 December 2026](docs/progress_update_2026-12-04.md).

## Ethics and safety

- All command-and-control traffic is generated inside an isolated virtual lab (VirtualBox Internal Networks). No real systems, networks, organisations or user data are involved.
- The lab has no internet access while an implant runs.
- Implant binaries, Sliver configuration and keys, raw captures and VM images are never committed to this repository (see `.gitignore`).
- The Sliver version used will be recorded here once the lab is built: not yet recorded.

## Repository layout

```
docs/        plans, design notes, reading log, progress updates
lab/         lab build notes and the lab diary
scripts/     capture and traffic-generation scripts
src/         feature extraction, model, evaluation, dashboard
data/        raw captures (not committed) and processed feature tables
notebooks/   exploratory data analysis
results/     tables and figures for the report
```

## Sources

See the [reading log](docs/reading_log.md).
