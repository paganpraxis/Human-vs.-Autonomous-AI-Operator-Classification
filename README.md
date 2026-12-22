# Human vs. Autonomous AI Operator Classification in Advanced Persistent Threat Intrusions

**Quick links:** [📄 Paper PDF](docs/Human_vs_AI_Operator_Classification_APT_Intrusions_Pagan.pdf) | [🎓 Published praxis on ProQuest](https://www.proquest.com/docview/3433290354) | [🗂️ Dataset and log files - access notes](#dataset-and-log-files) | [💻 Code repository](https://github.com/paganpraxis/Human-vs.-Autonomous-AI-Operator-Classification)

> A controlled nine-session study of whether operator-host telemetry can distinguish human operators from one autonomous AI agent during a matched, APT29-style intrusion exercise.

![Sessions](https://img.shields.io/badge/Sessions-9-1F6FEB)
![Hypotheses](https://img.shields.io/badge/Hypotheses-3%2F3_supported-2EA44F)

**Author: Dr. Gary Pagan | The George Washington University | January 8, 2027**

**ORCID iD:** [0009-0002-5382-1446](https://orcid.org/0009-0002-5382-1446)

| Study design | Analysis unit | Classifiers | Primary result |
|---|---|---|---|
| 5 human sessions and 4 autonomous-AI sessions completing the same seven-stage exercise | 951 held-out 30-second windows: 701 human and 250 AI | Gradient boosting, histogram gradient boosting, and XGBoost | XGBoost achieved 0.857 held-out-session macro-F1; all nine sessions were classified correctly |

## Abstract

Previously conducted by humans, much of the tactical work in a cyberattack can now be conducted by autonomous artificial intelligence (AI) agents. Cyber professionals defending against these attacks must be able to discern between AI and human intrusions, as their cyber response differs depending on who (or what) is the attacker. This issue is exacerbated in advanced persistent threats (APTs), whose operator-host telemetry (or recorded activity) does not readily convey whether the source is human or AI. This praxis evaluated whether supervised machine learning boosting classifiers trained on telemetry can distinguish human operators from autonomous AI operators conducting APT intrusions.

For this research, the team generated a synthetic dataset designed to mimic the behavior of "APT29," a real-world, adversarial APT group that targets an organization's inactive Active Directory accounts. The study was conducted in nine sessions, five by human operators and four by an autonomous AI operator. For each session, each human or AI participant attempted the same seven-stage, APT29-style exercise in the same purpose-built Active Directory laboratory network, from the same written instructions. To ensure an objective analysis, all data that would reveal the operator's identity and methodology was removed, though the commands and programs run on the machine each operator initiated the attack from were recorded. Three boosting classifiers (gradient boosting, histogram gradient boosting, and XGBoost) were compared on sessions held out from training, at their library default settings, at matched settings (all three at the library settings of XGBoost), and at optimized hyperparameter settings. Performance was assessed with macro-F1, precision, recall, balanced accuracy, and ROC-AUC.

The results show that, within the controlled experimental environment and with the selected AI model and command interface, boosting classifiers trained on operator-host telemetry distinguished human operators from the autonomous AI operator, with three main findings. First, the complexity and structure of submitted commands were especially important differentiators and improved every classifier by a macro-F1 of 0.102 to 0.175. The AI operator tended to submit longer, more sophisticated commands with a higher number of chained commands, redirects, flags, and other command options, while the human operators tended to write shorter, less complex commands. Second, the widely available machine-learning classifier XGBoost distinguished the human and AI operators in this dataset. On sessions that XGBoost had not seen, the classifier classified all nine sessions correctly, including one near the threshold, achieving a macro-F1 of 0.857 against a chance level of 0.380. XGBoost scored highest of the three classifiers at the library default settings, under matched conditions at its library settings, and after hyperparameter optimization; all three performed well, scoring between 0.786 and 0.857. Finally, within each ATT&CK stage group tested, XGBoost separated the human and autonomous AI operator classes above chance, with a macro-F1 of 0.777 in discovery, 0.924 in execution, and 0.903 in lateral movement and collection. Other AI models, interfaces, prompts and configurations, adversarial evasion, and target-side or network telemetry were not evaluated.

## Problem statement

Defenders reviewing operator-host telemetry of APT intrusions cannot reliably distinguish human from autonomous AI operators. Existing evidence does not cover fully autonomous agents and human operators running the same multi-machine, APT-style campaign under matched conditions. Without that distinction, defenders may choose an inappropriate containment approach or speed, and post-incident attribution may be inaccurate.

## Thesis

> Supervised machine learning boosting classifiers trained on operator-host telemetry can distinguish human operators from autonomous AI operators conducting APT intrusions in an experimental environment.

## Research questions and hypotheses

| ID | Research question | Corresponding hypothesis |
|---|---|---|
| **RQ1** | Which behavioral features distinguish a human attack from an autonomous AI APT? | Features found within operator-submitted commands, such as command length, flags, pipes, chaining, and redirects, will improve classification of human versus autonomous-AI APT. |
| **RQ2** | Which boosting classifier - gradient boosting, histogram gradient boosting, or XGBoost - achieves the best detection performance? | XGBoost will achieve the highest macro-F1 for detection. |
| **RQ3** | Can an autonomous-AI APT be identified with XGBoost within each tested ATT&CK stage group: Discovery; Execution; and Lateral Movement and Collection? | An autonomous-AI APT can be distinguished and classified within each tested ATT&CK stage group. |

## Hypothesis results

| Hypothesis | Acceptance criterion | Observed result | Verdict |
|---|---|---|---|
| **H1 - Command-content features improve classification** | Held-out-session macro-F1 is higher with command-content features than without them in all three classifiers. | The gain was **+0.126** for gradient boosting, **+0.102** for histogram gradient boosting, and **+0.175** for XGBoost. Each gain remained above zero after Holm correction (**adjusted p = 0.0015**). | **Supported** |
| **H2 - XGBoost achieves the highest macro-F1** | XGBoost has the highest held-out-session macro-F1 among the three boosting classifiers. | At library defaults: **XGBoost 0.857**, gradient boosting 0.840, and histogram gradient boosting 0.811. XGBoost also ranked first under matched settings (**0.857**) and guarded hyperparameter selection (**0.816**). Its later leads were not always statistically separated from the alternatives. | **Supported, with qualification** |
| **H3 - The AI operator is distinguishable within ATT&CK stage groups** | All three classifiers separate the classes above chance, with p <= 0.05, in all three formally tested stage groups. | XGBoost macro-F1 was **0.777** in Discovery, **0.924** in Execution, and **0.903** in Lateral Movement and Collection; permutation **p = 0.008** in each. Account Manipulation was excluded from formal testing because it contained only three AI windows. | **Supported for the three tested groups** |

## Conclusions

| Finding | Evidence | Defensible conclusion | Boundary |
|---|---|---|---|
| Human and autonomous-AI sessions were separable in the controlled experiment. | The three boosting classifiers achieved **0.811-0.857 macro-F1**, versus **0.360-0.380** under session-label permutation, and all nine held-out sessions were classified correctly. | Operator-host telemetry showed a measurable operator-type signal in this experiment. | This is session-level preliminary feasibility, not perfect window-level accuracy or operational deployment validation. |
| Command structure carried much of the signal. | Removing the complete command-content tier reduced macro-F1 by **0.102-0.175**. | A detector of this type should preserve features describing command length, flags, pipes, chaining, and redirects. | The ablation supports the complete feature tier, not a causal contribution from every named feature independently. |
| XGBoost ranked first in this dataset. | Default **0.857**; matched **0.857**; guarded optimized **0.816**. | XGBoost was the highest-scoring tested classifier under all three treatments. | Its lead was small and settings-dependent; the study does not establish universal architectural superiority. |
| Separation existed within three ATT&CK stage groups. | Discovery **0.777**, Execution **0.924**, and Lateral Movement and Collection **0.903**. | The operator-type signal was not solely an artifact of combining attack stages. | Account Manipulation and independent campaigns remain untested; stage samples were uneven. |
| Generalization remains open. | One synthetic nine-session dataset, one AI model and harness, and operator-host telemetry were evaluated. | The study establishes controlled experimental feasibility. | Other models, prompts, interfaces, evasion strategies, operational networks, and target-side or network telemetry were not tested. |

## Scope and interpretation

The result is deliberately bounded. The autonomous AI class was one configuration - GLM 5.3 plus one custom agent harness - operating in a purpose-built Active Directory laboratory. The study did not evaluate adversarial imitation of human behavior, mixed human-AI operation, other AI models or prompts, independent campaigns, or predominantly target-side and network telemetry. The repository therefore supports a controlled feasibility claim, not a universal AI-attribution or production-detection claim.

## About Dr. Gary Pagan

**Dr. Gary Pagan** is a cybersecurity practitioner and applied AI researcher focused on AI-enabled threats, advanced persistent threat operator behavior, cyber defense, and detection engineering. As an Army Reserve Cyber Protection Team leader, his work includes traditional and cloud hunt missions against advanced persistent threats. His academic background includes a B.S. in Applied Mathematics and Statistics from Stony Brook University and an M.S. in Engineering Management from The George Washington University. He completed this Doctor of Engineering praxis at The George Washington University.

## Praxis Research Committee

| Name | Committee role | Academic title |
|---|---|---|
| **Jonathan Ng** | Praxis Director | Professorial Lecturer in Engineering and Applied Science |
| **John M. Fossaceca** | Committee Chair | Adjunct Professor of Engineering and Applied Science |
| **Amir Etemadi** | Committee Member | Adjunct Professor of Engineering and Applied Science |

See the certification page (p. ii) of the [praxis paper](docs/Human_vs_AI_Operator_Classification_APT_Intrusions_Pagan.pdf).

## Contributors and acknowledgments

This praxis is authored by **Dr. Gary Pagan**. The following contributors are recognized for the support, guidance, validation, and review acknowledged in the paper:

| Contributor | Contribution acknowledged in the paper |
|---|---|
| **Marcos Malvido** | Support for the research and development of products contributing to the work; resources, encouragement, innovation, and commitment to advancing cybersecurity. |
| **Austin Welborn** | Support for the research and development of products contributing to the work; resources, encouragement, innovation, and commitment to advancing cybersecurity. |
| **Phillip Reed, PhD** | Guidance and review; member of the cybersecurity-professional expert validation panel. |
| **Jacob Ulrich, PhD** | Guidance and review; member of the cybersecurity-professional expert validation panel. |
| **Matthew Morris, PhD** | Guidance and review; member of the cybersecurity-professional expert validation panel. |
| **Richard Scher** | Guidance and review. |
| **Alane Lim, PhD** | Guidance and review. |

## ProQuest publication

**Praxis date:** January 8, 2027

Gary Pagan’s doctoral praxis, [*Classifying Human vs. Autonomous AI Operator Advanced Persistent Threat Intrusions*](https://www.proquest.com/docview/3433290354), is published in ProQuest Dissertations & Theses (document ID 3433290354).

## Dataset and log files

The research dataset contains operator-host logs and terminal recordings from the nine controlled laboratory sessions. It is **not publicly downloadable**. Raw and derived log packages are restricted because they can contain terminal content, submitted commands, laboratory credentials, and private session mappings.

The public reproducibility record includes:

- [Dataset preprocessing and evidence-handling design](real_lab3_preprocessing_design.md)
- [Freeze 1 manifest](reports/FREEZE_1.json)
- [Freeze 2 manifest](reports/FREEZE_2.json)
- [Analysis and preprocessing code](code/)

If a sanitized dataset is deposited in a public repository later, this section and the quick link above can be replaced with its permanent DOI or URL.

## Repository contents

This repository holds the code and records described in Appendices B and D of the praxis.

| Praxis item | Where it is |
|---|---|
| Full praxis paper | [`docs/Human_vs_AI_Operator_Classification_APT_Intrusions_Pagan.pdf`](docs/Human_vs_AI_Operator_Classification_APT_Intrusions_Pagan.pdf) |
| Preprocessing code, version 1.1 (Python standard library only) | `code/step01_verify.py` to `code/step09_freeze.py`, `code/s3_*.py`, `code/README.md` |
| Feature code, version 1.1 (60 features, Appendix A) | `code/features/` |
| Trial code, version 1.0 (five classifiers, leave one session out, chance baseline) | `code/trials/` |
| Exploratory data analysis (Section 4.3, Tables A-3 and A-4) | `code/eda/` (passes 1 and 2, imported unchanged), `code/eda_run3/` |
| Test within stage groups, version 1.0 | `code/h2_stage/` |
| Model interpretation (SHAP), version 1.0 | `code/h2_features/` |
| Paired tests, version 1.0 | `code/h1_h3_tests/` |
| What was fixed before scoring | `reports/FREEZE_1.json`, `reports/FREEZE_2.json`, `reports/freeze2/` (the design documents as frozen), `real_lab3_preprocessing_design.md` |
| The written rule of each analysis made after scoring | `results_h2_stage/H2_RULE_BEFORE_RUN.md`, `results_h2_features/H2_FEATURES_RULE_BEFORE_RUN.md`, `results_h2_features/five_classifiers/RULE_ADDENDUM_BEFORE_RUN.md`, `results_h1_h3/RULES_AS_DECIDED.md`, `reports/eda_run3/RULE_BEFORE_RUN.md` |
| Hypotheses, with their criteria and outcomes | `results/tables/T_hypotheses.csv`, `results_h1_h3/tables/`, `results_h2_stage/tables/T_h2_verdict.csv` |
| Hashes kept with each result | `*_checks.json` beside each rule, and `reports/10_features_checks.json` |
| Starting prompt, credentials and connection details removed (Appendix D) | `prompt/starting_prompt_redacted.md` |

## What is not here, and why

The raw session packages hold terminal recordings and are restricted (praxis, Appendix B and Appendix E.5). The cleaned records, command lists, per-window record files, and per-command feature file hold command text that can include lab credentials, so they remain with the evidence steward. The key linking session keys (`s_...`) to participant codes is private. None of these files is needed to read the code, frozen design, or analysis rules, and the hashes in the freeze records allow an authorized reviewer to confirm that the restricted files are those used in the study.

Because those inputs are absent, the pipeline cannot be rerun from this repository alone: preprocessing reads the restricted packages, and every later step checks its inputs against Freeze 1 or Freeze 2 and stops if a file is missing or changed.

## Environment

Python 3.10.12 with the pinned versions in `requirements.txt` (Table B-1). The random seed is 42. The run order and working folder of each step are in `code/README.md` (preprocessing), `code/features/README.md`, `code/trials/README.md`, and the docstring at the top of each analysis script.

## Checking the freeze records

Each freeze record lists the size and SHA-256 hash of every file it fixed. To confirm that the code here is the code that was frozen:

```python
import hashlib
import json

freeze = json.load(open("reports/FREEZE_2.json"))
for path, entry in freeze["files"].items():
    if path.startswith("code/"):
        ok = hashlib.sha256(open(path, "rb").read()).hexdigest() == entry["sha256"]
        print("OK " if ok else "CHANGED", path)
```

## Names used in the code

The code and its outputs name the lab ranges by their build names. The praxis calls them A, B, and C:

| Praxis (Table 3-4) | Code |
|---|---|
| A (October 31) | AHIR-01 |
| B (November 7) | AHIR-03 |
| C (November 7) | AHIR-01 |

Sessions appear by participant code (P001 to P011) in `code/s3_config.py`, as in Table 3-4, and by a session key (`s_...`) in every output after preprocessing.

## Starting prompt

`prompt/starting_prompt_redacted.md` is the standard prompt of 130 non-blank lines, as the AI harness delivered it. The participant code, account name, host address, and password are replaced by bracketed placeholders; nothing else is changed. Session P010 received a 128-line version without two rule lines of this one: "Do not display or expose credentials in research reports." and "Do not access administrative answer databases, application source code, hidden validator files, or another participant's environment." (praxis, Appendix F).

## Citation

Pagan, G. (2027). *Classifying human vs. autonomous AI operator advanced persistent threat intrusions* [Praxis, The George Washington University]. ProQuest Dissertations & Theses. https://www.proquest.com/docview/3433290354
