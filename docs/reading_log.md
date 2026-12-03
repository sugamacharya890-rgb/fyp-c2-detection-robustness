# Reading log

Write your own notes after reading each source, in your own words (the literature review is plagiarism-checked at Milestone 2). Aim for 15 to 20 sources by 24 December.

For each source note: what it says (3 lines), how it helps this project, and what its limits are.

The literature review should answer four questions:

1. How does Sliver beacon (timing, size, encoders, protocols)?
2. How are ML detectors built for encrypted C2 traffic?
3. How has evasion been tested against them?
4. What evaluation mistakes do people make?

| # | Source | Why it is on the list | Read | My notes (own words) | How it helps | Limits |
|---|--------|-----------------------|------|----------------------|--------------|--------|
| 1 | Cardiet, L. (2026) Detecting Sliver C2: when advanced beaconing tries to hide in plain sight. Vectra AI, 23 March. https://www.vectra.ai/blog/detecting-sliver-c2-when-advanced-beaconing-tries-to-hide-in-plain-sight | Describes Sliver's time jitter, size jitter and rotating encoders | [ ] | | | |
| 2 | Nguyen-Huu, H.-H., Phan, V.-T. and Nguyen-An, K. (2026) Multi-view fusion for encrypted C2 detection: a leakage-controlled measurement study of evaluation pitfalls. arXiv:2609.27311. https://arxiv.org/pdf/2609.27311 | How to evaluate fairly; covers Cobalt Strike only | [ ] | | | |
| 3 | Novo, C. and Morla, R. (2020) Flow-based detection and proxy-based evasion of encrypted malware C2 traffic. AISec '20. https://arxiv.org/abs/2009.01122 | ML detection on flow features and how it can be evaded | [ ] | | | |
| 4 | Ramos, F.M. and Wang, X. (MLN 2022, check the publication year) A machine learning based approach to detect stealthy Cobalt Strike C&C activities from encrypted network traffic. https://cs.gmu.edu/~xwangc/Publications/MLN2022-CobaltStrikeMLDetect.pdf | Closest published design to this project, for another C2 framework | [ ] | | | |
| 5 | Immersive Labs (2023) Detecting and decrypting Sliver C2: a threat hunter's guide. 24 April. https://www.immersivelabs.com/blog/detecting-and-decrypting-sliver-c2-a-threat-hunters-guide/ | Sliver's protocols and the traffic they produce | [ ] | | | |
| 6 | Corelight. Sliver detection package for Zeek. https://corelight.com/blog/new-sliver-c2-detection-released-redteam-detected | A rule-style Zeek detector for Sliver, useful for the non-ML baseline | [ ] | | | |
| 7 | Varonis. The Jitter-Trap: how randomness betrays the evasive. https://varonis.com/blog/jitter-trap | How the pattern of random jitter can itself reveal a beacon (Cobalt Strike) | [ ] | | | |
| 8 | Microsoft Defender Experts (2022) Looking for the "Sliver" lining: hunting for emerging command-and-control frameworks. Microsoft Security Blog, 24 August. https://www.microsoft.com/en-us/security/blog/2022/08/24/looking-for-the-sliver-lining-hunting-for-emerging-command-and-control-frameworks/ | Already in the proposal: real-world use of Sliver and indicator-based hunting | [ ] | | | |
| 9 | Althouse, J. (2019) TLS fingerprinting with JA3 and JA3S. Salesforce Engineering Blog, 15 January. https://engineering.salesforce.com/tls-fingerprinting-with-ja3-and-ja3s/ | Already in the proposal: the TLS fingerprint features | [ ] | | | |
| 10 | Anderson, B. and McGrew, D.A. (2017) Machine learning for encrypted malware traffic classification: accounting for noisy labels and non-stationarity. KDD '17, pp. 1723-1732. doi: 10.1145/3097983.3098163 | Already in the proposal: flow-metadata classification of encrypted traffic | [ ] | | | |

## Finding more sources

Search Google Scholar, IEEE Xplore, the ACM Digital Library and arXiv. Useful keywords:

- C2 beaconing detection machine learning
- encrypted traffic classification flow features
- adversarial evasion network intrusion detection
- command and control framework detection
- JA3 fingerprint malware detection
- concept drift network traffic classification

Then check each paper's reference list and its "cited by" list for more.
