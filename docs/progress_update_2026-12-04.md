# Progress update, 4 December 2026

Project: Evaluating ML-Based C2 Detection Robustness Against Sliver's Traffic Jitter and Evasion Techniques

## What I have done so far

- Planned the schedule: a Gantt chart against the college milestones, with 4 hours of work per day and team meetings every Thursday ([Gantt chart](img/gantt.png)).
- Wrote the experiment card (draft v0.1): the question, the six Sliver scenarios, two experiments, the measures, and the rules that stop fake results ([experiment card](experiment_card.md)).
- Drafted the lab design (draft v0.1): three VirtualBox VMs on isolated Internal Networks, with all analysis on the main computer ([lab design](lab_design.md)).
- Set up the project repository with the README, docs and folder structure. Capture files, implants and VM images are excluded by `.gitignore`.
- Started the literature review: a reading list of 10 sources is prepared. EDIT: write how many sources you have read and logged so far, for example "3 sources read and logged".
- EDIT: add one line here only if it is true, for example "Created the Kali, Ubuntu victim and Ubuntu monitor VMs and took a snapshot of each", or delete this line.

## Next steps

- Literature review: 15 to 20 sources logged and the draft written by 24 December (Milestone 2, due Fri 25 December).
- Design and test plan from 7 December (Milestone 3, due Fri 29 January).
- Lab build and first Sliver capture from 4 January.

## Decisions I need from my supervisor

1. Should I run Experiment A (train on baseline only, test on every scenario) as well as Experiment B (test per scenario on unseen sessions)?
2. What is one row of data: a single connection, or a window per machine pair?
3. How should the monitor see the traffic: monitor VM as router, or a VirtualBox network trace?
4. Where should benign traffic come from while the lab has no internet?
5. How many sources and what length do you expect in the literature review?

## Risks I am watching

- RAM: three VMs at once (risk 7 in the proposal). I will test this early, run VMs one at a time if needed, and train the model on the main computer after shutting the VMs down.
- Benign traffic that is too regular, so the model learns "scripted versus real" instead of "C2 versus normal".
- Sliver changing between versions: I will pin and record the version.
- Label quality: I will cross-check captured flows against the Sliver server's own log before labelling.
