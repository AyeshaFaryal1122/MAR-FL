# MAR-FL
Minority-Aware, Poisoning-Robust Federated Intrusion Detection Protecting rare IoT attacks when every device sees different traffic CICIoT2023 | 8 traffic families | 5 paired seeds | FAST-NUCES Islamabad

<div align="center">

<img src="assets/banner.svg" alt="MAR-FL: Minority-Aware, Poisoning-Robust Federated Intrusion Detection" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/Engine-NumPy-013243?logo=numpy&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-CICIoT2023--1M-orange)
![Topic](https://img.shields.io/badge/Federated_Learning-Intrusion_Detection-2a9d8f)
[![Kaggle](https://img.shields.io/badge/Run_on-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/YOUR-KAGGLE-NOTEBOOK-LINK)
[![Video](https://img.shields.io/badge/Watch-YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/YOUR_VIDEO_ID)

**Group 7, BAI-5B | Department of Artificial Intelligence, FAST-NUCES, Islamabad**

[Watch](#-watch-the-walkthrough) | [Problem](#-the-problem-in-30-seconds) | [Method](#-our-idea-mar-fl) | [Results](#-results-at-a-glance) | [Run it](#-run-it-yourself) | [Cite](#-cite-this-work)

</div>

---

## Watch the walkthrough

<div align="center">

[![Watch the MAR-FL video](assets/video-thumb.svg)](https://youtu.be/YOUR_VIDEO_ID)

*An 11-minute story-driven tour of the problem, the method, the code and the results. Click to watch.*

</div>

---

## The problem in 30 seconds

<div align="center"><img src="assets/problem.svg" alt="A guard with a high average score while a burglar slips through" width="100%"/></div>

Imagine **ten smart homes**, each with a digital security guard watching its network. The homes will not share their raw traffic, so the guards only share *what they learned*. That is **federated learning**.

The catch: every home sees different trouble. Most see loud floods of fake traffic. Only a few ever see the **rare, quiet attacks**, such as password guessing or web exploits. When the guards simply average their lessons, the loud crowd drowns out the rare burglar.

| In plain words | In technical terms |
|---|---|
| A digital security guard | Intrusion detection system (IDS) |
| Teamwork without sharing raw traffic | Federated learning (FL) |
| Different neighbourhoods, different threats | Non-IID (label-skewed) client data |
| A lying guard | Poisoned client (label-flip attack) |

> **Why it matters:** a security model that misses a rare attack may leave a device exposed, even when its average score looks great.

---

## Our idea: MAR-FL

<div align="center"><img src="assets/pipeline.svg" alt="MAR-FL pipeline" width="100%"/></div>

Think of the guards' weekly meeting, with four new rules:

| # | Rule (story) | What it is (technical) |
|---|---|---|
| 1 | Invite the people who saw the rare attacks | **Minority-coverage client sampling** (active when only some clients join a round, e.g. 50 clients) |
| 2 | Listen harder to quiet sounds | **Logit-adjusted loss** (tau = 1.0): rare classes carry more weight, no fake traffic is created |
| 3 | Ignore extreme opinions, cap everyone's voting power | **Capped client weights** (2 x median size) and a **weighted coordinate-wise trimmed mean** (beta = 0.10) |
| 4 | Keep the brain small | A **two-hidden-layer MLP** (44 > 64 > 32 > 8), 5,224 parameters |

```mermaid
flowchart LR
    A[Clients train locally<br/>logit-adjusted loss] --> B[Server caps weights<br/>and trims extremes]
    B --> C[New global model]
    C -->|next round, 100 in total| A
    C --> D[Evaluate: recall, attacks,<br/>privacy, cost]
```

---

## Results at a glance

<div align="center"><img src="assets/results.svg" alt="Rare attacks caught and attacks slipping through" width="100%"/></div>

All numbers are from the test set, strong skew (alpha = 0.1), 10 clients, five paired seeds (42 to 46), mean and standard deviation.

| What we measured | Plain averaging (FedAvg) | **MAR-FL** | Meaning |
|---|---|---|---|
| Minority-attack recall | 0.152 +/- 0.075 | **0.491 +/- 0.082** | About 15 vs 49 rare attacks caught per 100 |
| Attack success, 20% worst-case label flip | 0.367 +/- 0.185 | **0.066 +/- 0.066** | Far fewer rare attacks slip through (descriptive) |
| Membership-inference AUC | about 0.50 | **0.4979** | Near chance for this attack |
| Model size / compute | - | 5,224 parameters, 10,240 FLOPs per flow | Small enough for a tiny gateway |
| Communication | 417,920 bytes per round | same, plus 450,880 bytes once | Almost no extra traffic |

**Statistical evidence.** Pooled paired minority-recall gain over FedAvg: **+0.418** (Holm p = 0.000011). At alpha = 0.1, 10 clients: **+0.339** (95% CI +0.276 to +0.403). Removing the logit-adjusted loss lowers clean minority recall by 0.322 and raises attack success by 0.567, so it is the clearest driver.

<details>
<summary><b>Honest trade-offs (click to open)</b></summary>

- **Overall quality did not improve:** macro-F1 0.592 vs 0.607, accuracy 0.686 vs 0.734.
- **False alarms rise.** When a whole attack family was hidden from training, detection was high (DoS 1.000, Recon 0.902, Web 0.991) but benign false alarms were 0.998, 0.554 and 0.792 (3 seeds).
- **Versus FedAvg + SMOTE** (copying rare examples), the recall gain is **inconclusive**: +0.130, 95% CI -0.158 to +0.418.
- **Survival score 0.50:** in each run exactly one of the two rare families reaches the 0.50 recall bar, never both.
- **Convergence:** at alpha = 0.1, MAR-FL did not reach 90% of the centralized validation target.
- **Coverage sampling is inactive at 10 clients** (everyone joins every round); it only matters in the 50-client tests.
- **Cost numbers** come from single-thread CPU emulation, not physical edge devices.

</details>

---

## Fair and leak-safe by design

- **Split first:** 70/15/15 train/validation/test after near-duplicate removal; scaling fitted on training data only.
- **Automatic leak tests** stop the run if the same record appears in two splits.
- **Same everything for every method:** saved client partitions, initialisation, tuning budget (validation only), and the test set used once.
- **Five paired seeds**, t-based confidence intervals, and no hand-typed numbers: every table and figure is generated from `results_log.csv`.
- **Dataset:** CICIoT2023-1M, 937,792 unique flows, 8 families (Benign, BruteForce, DDoS, DoS, Mirai, Recon, Spoofing, Web), 44 features. Minority classes: Web (2.65%) and BruteForce (1.39%).

---

## Run it yourself

**On Kaggle (recommended, CPU session):**

1. Open the notebook: [`notebook/Phase3_Complete_MARFL_MemberA_MemberB.ipynb`](notebook/Phase3_Complete_MARFL_MemberA_MemberB.ipynb) in a new Kaggle notebook.
2. Attach the dataset **ciciot2023-1m** (or your saved processed outputs) as an input.
3. Run all cells top to bottom. Without real data the notebook falls back to a toy dataset and watermarks every output as a dry run.
4. Outputs land in `/kaggle/working/`: `results_log.csv`, `figures/`, `tables/`, `manifest.json`.

**Locally:**

```bash
git clone https://github.com/i240019-star/MAR-FL.git
cd MAR-FL
pip install numpy pandas scipy scikit-learn matplotlib jupyter
jupyter notebook notebook/Phase3_Complete_MARFL_MemberA_MemberB.ipynb
```

> Long runs are resumable: finished runs are skipped when you run the notebook again. The notebook has a `QUICK` preset for testing and a full `TIER1` preset for the reported results.

---

## Repository map

```text
MAR-FL/
├── README.md
├── assets/                  # animated banner, diagrams and video thumbnail
├── notebook/                # the complete experiment notebook (data to statistics)
├── docs/                    # poster, paper draft, slides
└── results/                 # result tables and figures (optional)
```

*Adjust this map to match the files you upload.*

---

## Limitations and next steps

- [x] Rare-attack recall and worst-case poisoning tested on CICIoT2023-1M
- [ ] Lower false alarms and raise overall accuracy
- [ ] Adaptive (smart) attackers
- [ ] Secure aggregation and differential privacy
- [ ] Cross-dataset transfer and timestamped traffic for concept drift
- [ ] Profiling on real devices (Raspberry Pi, Jetson)

Current limits: one dataset, label skew only, non-adaptive attacker, no cross-dataset transfer, drift or physical-device validation.

---

## Cite this work

```bibtex
@misc{marfl2026,
  title  = {MAR-FL: A Minority-Aware, Poisoning-Robust Federated Intrusion Detection System},
  author = {Faryal, Ayesha and Mirza, Zainab Ali},
  year   = {2026},
  note   = {Department of Artificial Intelligence, FAST-NUCES, Islamabad. https://github.com/i240019-star/MAR-FL}
}
```

**Dataset:** Neto, E. C. P. et al. *CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment.* Sensors, 2023 (the Kaggle CICIoT2023-1M subset is a third-party copy; check its description and licence).

---

<div align="center">

**Ayesha Faryal** | **Zainab Ali Mirza**

*Judge a security system by the attack it misses, not by its average score.*

</div>
