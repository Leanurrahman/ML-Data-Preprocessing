# AutoSOC: Confidence-Aware Multi-Stage Attack Correlation

**Research title:** A Confidence-Aware AutoSOC Framework for Multi-Stage Attack Correlation in IIoT Networks

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/ML-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Notebook-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-ToN--IoT-2E7D32)
![Status](https://img.shields.io/badge/Status-Research%20Prototype-64748B)

An end-to-end cybersecurity research prototype that transforms industrial network-flow predictions into structured, prioritized attack-campaign candidates for Security Operations Center (SOC) analysts.

> **Key idea:** Detect attacks, reject uncertain predictions, correlate related events, identify candidate multi-stage campaigns, and recommend evidence-based defensive actions. The system does not execute containment actions or claim to prove complete attack chains.

| Held-out accuracy | Filtered external agreement | Correlated campaigns | Multi-stage candidates |
| :---: | :---: | :---: | :---: |
| **98.74%** | **93.07%** at 41.57% coverage | **2,576** | **4** |

## Table of contents

- [1. Introduction](#1-introduction)
- [2. Research objectives and contributions](#2-research-objectives-and-contributions)
- [3. Dataset and features](#3-dataset-and-features)
- [4. Proposed framework](#4-proposed-framework)
- [5. Methodology and worked example](#5-methodology-and-worked-example)
- [6. Technology and model selection](#6-technology-and-model-selection)
- [7. Experimental results](#7-experimental-results)
- [8. Actual campaign investigation example](#8-actual-campaign-investigation-example)
- [9. Base paper and related work](#9-base-paper-and-related-work)
- [10. How to run the project](#10-how-to-run-the-project)
- [11. Limitations and future work](#11-limitations-and-future-work)
- [12. Conclusion](#12-conclusion)

## 1. Introduction

Industrial Internet of Things (IIoT) networks connect industrial machines, sensors, controllers and other systems. Their network traffic can contain normal activity as well as scanning, credential attacks, ransomware, denial-of-service attacks and other threats.

A conventional intrusion detection system (IDS) classifies individual network events. However, SOC analysts must also determine which events are reliable, which events are related, whether the evidence suggests multiple attack stages, and which incidents deserve immediate investigation.

For example, a model might identify many scanning events and a few ransomware predictions from the same source. Simply placing these events together does not establish a real multi-stage attack: the ransomware predictions may be incorrect. AutoSOC therefore introduces confidence filtering, temporal grouping and explicit evidence checks before reporting a multi-stage candidate.

## 2. Research objectives and contributions

| Research problem | Proposed solution |
| --- | --- |
| Strong test accuracy may not translate to reliable predictions on separate network files. | Evaluate external agreement and use confidence-aware filtering before correlation. |
| Millions of individual network events are difficult to investigate separately. | Actor-centric temporal correlation groups events by source IP and inactivity interval. |
| Isolated or incorrect predictions can create misleading multi-stage sequences. | Require minimum label support, stage progression and target relationships. |
| Detection output alone does not establish investigation priority. | Add contextual ATT&CK mapping, heuristic risk scoring, evidence summaries and advisory responses. |
| Predicted campaigns may not match actual attack evidence. | Perform separate ground-truth validation after campaign construction. |

**Main contribution:** A lightweight, integrated workflow combining confidence-aware threat detection, noise-aware campaign correlation and evidence-based SOC decision support, with separate event-level and campaign-level evaluation. Random Forest, temporal grouping and ATT&CK are established techniques; the contribution is their integration and empirical assessment, not the invention of these individual methods.

## 3. Dataset and features

### 3.1 Dataset source

The project uses the public **ToN-IoT Network Dataset**, developed for IoT/IIoT cybersecurity research.

- Dataset website: [ToN-IoT datasets — UNSW Canberra](https://research.unsw.edu.au/projects/toniot-datasets)
- Dataset paper: [Alsaedi et al. (2020), TON IoT Telemetry Dataset](https://doi.org/10.1109/ACCESS.2020.3022862)

Three groups of files from the same dataset are used, rather than three independent datasets:

| File group | File names | Purpose |
| --- | --- | --- |
| Labelled training/test data | `train_test_network.csv` | Train and evaluate the Random Forest classifier. |
| Timestamped network data | `Network_dataset_1.csv`, `Network_dataset_9.csv`, `Network_dataset_16.csv`, `Network_dataset_18.csv` | External prediction, confidence evaluation and campaign correlation. |
| Dedicated ground truth | `GroundTruth_Network_1.csv`, `GroundTruth_Network_9.csv`, `GroundTruth_Network_16.csv`, `GroundTruth_Network_18.csv` | Validate campaign candidates after detection and correlation. |

The labelled file originally contains **211,043 rows and 44 columns**. After exact duplicate removal, 190,474 records remain. The external evaluation covers 3,679,768 timestamped records with recognized reference labels.

### 3.2 Attack classes and analytical stages

The model predicts one of ten classes: normal traffic or one of nine attack types.

| Class | Meaning | Analytical stage in AutoSOC |
| --- | --- | --- |
| Normal | Legitimate network activity. | Not forwarded to correlation. |
| Scanning | Searching for network hosts, ports or services. | Reconnaissance / Discovery |
| XSS | Cross-site scripting: malicious script injection into a web application. | Initial Access |
| Injection | Malicious input or commands supplied to an application. | Initial Access |
| Password | Unauthorized password guessing or credential attacks. | Credential Access |
| MITM | Man-in-the-middle: interception or manipulation of communication. | Credential Access |
| Backdoor | Unauthorized access through a hidden access mechanism. | Persistence |
| Ransomware | Malware that locks or encrypts systems or files for ransom. | Impact |
| DoS | Denial of service: disrupting service availability. | Impact |
| DDoS | Distributed denial of service: disruption from multiple sources. | Impact |

The stage mapping is an analytical approximation inspired by MITRE ATT&CK, not proof that every labelled event corresponds to a verified tactic or technique.

### 3.3 Sixteen numerical input features

| Group | Features used | What they describe |
| --- | --- | --- |
| Ports and duration | `src_port`, `dst_port`, `duration` | Connection endpoints and duration. |
| Byte statistics | `src_bytes`, `dst_bytes`, `missed_bytes`, `src_ip_bytes`, `dst_ip_bytes` | Data volume and missing byte information. |
| Packet statistics | `src_pkts`, `dst_pkts` | Packet counts. |
| DNS | `dns_qclass`, `dns_qtype`, `dns_rcode` | DNS query and response properties. |
| HTTP | `http_request_body_len`, `http_response_body_len`, `http_status_code` | HTTP request and response properties. |

The `type` column is the classification label. `src_ip`, `dst_ip` and `ts` are used for correlation, not as Random Forest input features. The current implementation uses a fixed numeric feature set, not PCA or automated feature selection.

## 4. Proposed framework

The framework separates **model development**, **operational inference** and **offline evaluation**. Ground-truth labels do not decide which events are forwarded or how campaigns are constructed.

```mermaid
flowchart TD
    A["Labelled ToN-IoT training file"] --> B["Data cleaning and 16 numerical features"]
    B --> C["Stratified 80 / 20 train-test split"]
    C --> D["Train Random Forest: 150 trees"]
    C --> E["Held-out test data"]
    D --> F["Held-out classification evaluation"]
    E --> F
    X["Four timestamped network files"] --> Y["Numeric preprocessing"]
    Y --> G["Attack prediction and confidence"]
    D --> G
    G --> H{"Confidence at least 0.80?"}
    H -->|No| J["Exclude from correlation"]
    H -->|Yes| K{"Predicted malicious?"}
    K -->|No| J
    K -->|Yes| L["Actor-centric temporal correlation"]
    L --> M["Stage mapping and evidence checks"]
    M --> N["Classify campaigns and select multi-stage candidates"]
    N --> O["ATT&CK context and risk scoring"]
    O --> P["Evidence-based incident investigation"]
    P --> Q["Advisory response recommendation"]
    N --> R["Offline campaign validation"]
    GT["Four dedicated ground-truth files"] --> R
    Q --> S["Final reports and metrics"]
    R --> S
    G -.-> T["External agreement and coverage evaluation"]
    T --> S
    F --> S
```

**Operational flow:** Network telemetry → Random Forest → Confidence filtering → Actor-centric correlation → Noise-aware campaign inference → Threat context → Risk scoring → Incident investigation → Response recommendation.

## 5. Methodology and worked example

### 5.1 Data preprocessing

1. Remove exact duplicate rows from the labelled dataset.
2. Normalize attack labels to lowercase and remove surrounding whitespace.
3. Convert the 16 selected features to numerical values. Replace invalid/infinite values with missing values and fill missing numerical values with zero.
4. Split the cleaned data into 80% training and 20% held-out testing with class stratification and `random_state=42`.

### 5.2 Random Forest threat detection

The classifier uses the following settings from the final notebook:

```python
from sklearn.ensemble import RandomForestClassifier

threat_model = RandomForestClassifier(
    n_estimators=150,
    random_state=42,
    n_jobs=-1,
    class_weight="balanced_subsample"
)
threat_model.fit(X_train, y_train)
```

A Random Forest is an ensemble of decision trees. Each tree learns decision rules from a bootstrap sample of the training data and considers randomly selected features at splits. Their combined class probabilities determine the final predicted class.

```python
predictions = threat_model.predict(X)
probabilities = threat_model.predict_proba(X)
confidence = probabilities.max(axis=1)
```

**Illustrative example:** If the averaged DDoS probability across all 150 trees is 0.90, and it is the largest class probability, the prediction is DDoS with a confidence score of 90%. In a simplified hard-voting illustration, 135 of 150 trees voting for DDoS would also give 90%. The real implementation uses averaged probabilities, not just vote counts.

### 5.3 Confidence-aware filtering

The external files are processed in chunks of 200,000 rows. The trained model produces an attack label and confidence for each record. Reference labels are used to measure agreement, not to decide operational forwarding.

Only predictions satisfying both conditions are selected:

```python
autonomous_mask = (predictions != "normal") & (confidence >= 0.80)
```

| Example prediction | Confidence | Forward to correlation? |
| --- | ---: | --- |
| Scanning | 0.95 | Yes |
| Ransomware | 0.55 | No — low confidence |
| Normal | 0.98 | No — normal prediction |
| DDoS | 0.92 | Yes |

Invalid required correlation fields are also excluded. A confidence score is not a calibrated probability of actual compromise.

### 5.4 Actor-centric temporal correlation

Selected events are grouped by source IP, sorted by timestamp and separated into sessions. A new campaign starts when the gap between consecutive events from the same source exceeds 30 minutes (1,800 seconds). A campaign can include multiple destinations.

**Illustrative grouping example:**

| Source | Destination | Time | Predicted attack | Campaign |
| --- | --- | --- | --- | --- |
| IP-A | Host-1 | 10:00 | Scanning | A1 |
| IP-A | Host-2 | 10:05 | Scanning | A1 |
| IP-A | Host-1 | 10:10 | Ransomware | A1 |
| IP-B | Host-2 | 10:15 | DDoS | B1 |
| IP-A | Host-1 | 11:00 | Scanning | A2 |

Five individual events become three campaigns. The last IP-A event starts a new session because its gap from the previous IP-A event is 50 minutes. These illustrative rows demonstrate grouping only; they do not satisfy the minimum event-count rule for multi-stage inference.

### 5.5 Noise-aware candidate multi-stage inference

An attack label is treated as meaningful only when it satisfies both minimum support conditions. Supported labels are ordered by their first occurrence, mapped to analytical stages, and checked for progression and shared targets.

| Parameter | Final setting |
| --- | ---: |
| Inactivity gap | 1,800 seconds |
| Minimum events per supported attack label | 10 |
| Minimum share of campaign events per label | 0.5% |
| Minimum supported attack labels | 2 |
| Minimum distinct analytical stages | 2 |
| Minimum increasing stage subsequence length | 2 |
| Minimum forward transition ratio | 75% |
| First-to-last stage progression | Last stage rank must exceed first stage rank |
| Minimum adjacent attack-label target overlap ratio | 50% |

**Example:** A 100-event campaign containing 99 scanning predictions and one ransomware prediction fails the ransomware support requirement. A campaign containing 60 scanning and 40 ransomware predictions passes the count/share checks; if the scanning stage precedes the impact stage and their target sets overlap, it can qualify as a candidate multi-stage campaign.

```mermaid
flowchart LR
    A["One actor-centric campaign"] --> B["Filter weak attack labels"]
    B --> C{"At least two supported labels?"}
    C -->|No| D["Single-stage"]
    C -->|Yes| E{"Distinct stages and progression and target evidence?"}
    E -->|No| F["Non-progressive multi-alert"]
    E -->|Yes| G["Candidate multi-stage"]
```

Candidate does not mean confirmed causal attack chain. Correlation identifies a plausible relationship, not proof of attacker identity or successful attack execution.

### 5.6 Threat intelligence context

The framework adds ATT&CK-inspired context to the supported attack labels. For example, scanning is associated with T1046 (Network Service Scanning), DDoS with T1498 (Network Denial of Service), and ransomware with T1486 (Data Encrypted for Impact). XSS, injection and backdoor labels receive broader context where exact technique assignment requires more evidence.

This is static contextual enrichment, not a live CTI feed or proof of an actual ATT&CK technique.

### 5.7 Campaign risk scoring

Risk is a heuristic priority score from 0 to 100, computed from four components in the final code:

| Component | Maximum | Calculation |
| --- | ---: | --- |
| Severity | 40 | Maximum severity of the supported attack labels. |
| Event evidence | 20 | `clip(log10(total_events + 1) / 6 * 20, 0, 20)` |
| Confidence | 20 | `clip(mean_confidence * 20, 0, 20)` |
| Progression | 20 | `clip(progression_ratio * 20, 0, 20)` |

The notebook rounds the last three components to two decimals and clips their sum with severity to 0–100. Severity weights are prototype rules, not CVSS scores or independently calibrated probabilities.

**Worked risk-score example:** For the actual 557-event Scanning → Ransomware candidate, the maximum severity is 40 (ransomware). Event evidence is approximately 9.15, confidence is approximately 16.90 using the rounded mean confidence of 0.845, and the two-stage forward progression contributes 20. The approximate total is 86.05; the recorded score is **86.06**, calculated using the underlying unrounded confidence. The difference illustrates rounding in the displayed summary.

| Risk score | Priority | Advisory action |
| --- | --- | --- |
| 0 to below 25 | LOW | Monitor activity. |
| 25 to below 50 | MEDIUM | Review relevant logs and evidence. |
| 50 to below 75 | HIGH | Escalate for analyst investigation. |
| 75 to 100 | CRITICAL | Prioritize investigation and consider containment after analyst approval. |

### 5.8 Incident investigation and response recommendation

For each campaign, the system generates source and target information, time range, attack and stage sequences, supporting event counts, confidence, progression and target evidence, risk components, an investigation summary and defensive recommendations.

This is a rule-based evidence summary rather than an LLM-generated narrative or a per-alert SHAP/LIME explanation. It helps analysts decide what to review. It does not block traffic, isolate systems or execute other disruptive actions automatically.

### 5.9 Ground-truth validation

After campaign creation, the dedicated ground-truth files are searched for corresponding source, target relationships and time interval. Predicted attack-label sets and ordered sequences are then compared with the available reference evidence.

Let `P` be predicted attack labels and `G` be matching ground-truth attack labels.

| Metric | Calculation | Meaning |
| --- | --- | --- |
| Predicted label support | `size(P intersection G) / size(P)` | Fraction of predicted labels supported by ground truth. |
| GT coverage | `size(P intersection G) / size(G)` | Fraction of available GT labels captured. |
| Jaccard similarity | `size(P intersection G) / size(P union G)` | Overlap relative to all unique labels. |
| Ordered support | Predicted sequence is supported as an ordered subsequence. | Checks order, not just label membership. |
| Exact match | Predicted sequence equals the GT sequence. | Checks complete ordered equality. |

The reported implementation assigns zero coverage/support where there is no matching positive ground-truth evidence. Ground truth may itself be incomplete. No matching evidence does not automatically prove that an attack did not occur.

## 6. Technology and model selection

### 6.1 Why Random Forest?

- It works well with structured numerical/tabular data and can model nonlinear feature relationships.
- Multiple trees reduce dependence on a single decision tree and generally improve prediction stability.
- `predict_proba()` supplies the class-confidence scores needed by the proposed filtering stage.
- Built-in `feature_importances_` provides global model-level feature importance.
- It does not require feature scaling for ordinary tree-based splits and is practical in the project's CPU-based Colab workflow.
- `class_weight="balanced_subsample"` adjusts class weights within each bootstrap sample; it addresses class imbalance without claiming to eliminate minority-class errors.

**Why 150 trees?** It is the fixed ensemble size used in the final implementation, chosen as a practical baseline. No tree-count optimization or proof that 150 is the optimal value is reported.

### 6.2 What was and was not used?

| Technique / tool | Used? | Reason or research boundary |
| --- | :---: | --- |
| Random Forest | Yes | Supervised multiclass detection with probability outputs. |
| Fixed numeric feature selection | Yes | Sixteen original network attributes retained for a compact input representation. |
| PCA (Principal Component Analysis) | No | The model already uses 16 numerical features. Preserving original feature names supports feature-level interpretation; PCA would transform them into combined components. No PCA ablation was performed. |
| StandardScaler / MinMaxScaler | No | Ordinary RF splits do not require scaled features. |
| SMOTE / synthetic oversampling | No | The archived configuration uses `balanced_subsample` class weighting instead. |
| Single Decision Tree | Not evaluated | A forest aggregates many trees; a standalone tree is an alternative baseline for future comparison. |
| SVM / KNN / XGBoost | Not evaluated | The study focuses on the detection-to-campaign workflow rather than benchmarking every classifier. |
| CNN / LSTM / GNN | Not implemented | These are possible learned feature or relationship models. The prototype uses tabular RF and explicit IP/time rules instead. |
| SHAP / LIME | No | No per-alert XAI explanation is claimed. RF feature importance and campaign evidence are reported. |
| LLM / live CTI integration | No | Investigation and response use explicit rules and static ATT&CK context. |
| Google Colab + Drive | Yes | Notebook execution and storage of the input CSV files and reports. |
| Conda | No requirement | Conda is a package/environment manager, not an ML algorithm. The archived notebook runs in Colab using its Python environment. |

These explanations are design rationale, not evidence that the alternatives perform worse. A same-protocol comparison is future work.

### 6.3 Software stack

| Tool | Role |
| --- | --- |
| Python | Main implementation language. |
| pandas | CSV reading, cleaning, grouping and reports. |
| NumPy | Numerical preprocessing and calculations. |
| scikit-learn | Random Forest, splitting and ML metrics. |
| Matplotlib | Confusion matrix and feature-importance plots. |
| Google Colab / Drive | Notebook runtime and data access. |
| MITRE ATT&CK | Reference taxonomy for analytical attack context. |

## 7. Experimental results

All numerical results below are from the archived final refined five-cell implementation and its research reports. Small examples in Section 5 are illustrative, not additional experimental results.

### 7.1 Data preparation and classification

| Metric | Result |
| --- | ---: |
| Original labelled records | 211,043 |
| Exact duplicates removed | 20,569 |
| Cleaned records | 190,474 |
| Training records | 152,379 |
| Held-out test records | 38,095 |
| Held-out accuracy | **98.74%** |
| Macro precision / recall / F1 | 0.965 / 0.971 / 0.968 |
| Weighted precision / recall / F1 | 0.988 / 0.987 / 0.987 |

Accuracy is the fraction of correct test predictions. Precision measures how many predictions of a class are correct; recall measures how many reference examples of the class are found; F1 combines precision and recall. Macro averages give equal weight to classes, while weighted averages account for class support.

The 98.74% accuracy is from a stratified held-out split of the same labelled file, not a measure of full-system deployment accuracy.

### 7.2 External agreement and confidence filtering

The same trained model was evaluated on 3,679,768 recognized-label records in the four separate timestamped network files. Overall agreement was **56.30%**, revealing a substantial generalization gap.

| Confidence threshold | Agreement among retained predictions | Coverage of evaluated predictions |
| ---: | ---: | ---: |
| 0.70 | 89.88% | 45.54% |
| **0.80 (selected)** | **93.07%** | **41.57%** |
| 0.90 | 95.08% | 37.47% |

- Agreement = matching predictions / evaluated retained predictions.
- Coverage = retained evaluated predictions / all evaluated predictions.
- At 0.80, agreement increases by 36.77 percentage points relative to unfiltered external agreement, while 58.43% of evaluated records are excluded.

**Example:** Out of 10,000 records at the reported rates, approximately 4,157 pass the confidence threshold and approximately 3,869 of those agree with the reference label. The 93.07% figure applies only to the retained subset; it is not the accuracy of all external records.

### 7.3 Correlation and campaign results

| Metric | Final result |
| --- | ---: |
| High-confidence predicted malicious events entering correlation | 1,253,175 |
| Total actor-centric campaigns | 2,576 |
| Single-stage campaigns | 2,557 |
| Correlated multi-alert (non-progressive) campaigns | 15 |
| Candidate multi-stage campaigns | 4 |
| Flow-to-campaign compression | **99.79%** |

```mermaid
flowchart TD
    A["3,679,768 evaluated external records"] --> B["56.30% overall agreement"]
    A --> C["Confidence filtering: threshold 0.80"]
    C --> D["41.57% coverage / 93.07% agreement"]
    C --> E["Malicious prediction selection and valid correlation fields"]
    E --> F["1,253,175 predicted malicious events"]
    F --> G["2,576 actor-centric campaigns"]
    G --> H["2,557 single-stage"]
    G --> I["15 non-progressive"]
    G --> J["4 multi-stage candidates"]
    J --> K["GT validation: 37.50% Jaccard / 75% coverage"]
    K --> L["0 complete ordered sequence matches"]
```

Flow-to-campaign compression = `(1 - 2576 / 1253175) * 100` = **99.79%**. It measures the reduction in the number of objects when flow records are grouped into campaigns, not a measured reduction in real SOC alerts, analyst workload or actual attacks.

### 7.4 Four final candidate campaigns

| Source IP | Predicted sequence | Events | Targets | Mean confidence | Risk / 100 | Matching GT attack evidence |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 192.168.1.31 | XSS → DDoS | 320,552 | 5 | 96.9% | 91.73 | None |
| 192.168.1.194 | Scanning → Ransomware | 557 | 3 | 84.5% | 86.06 | Scanning only |
| 192.168.1.190 | Scanning → Ransomware | 406 | 5 | 84.1% | 85.52 | Scanning only |
| 192.168.1.133 | Scanning → Ransomware | 85 | 3 | 83.5% | 83.15 | Scanning only |

All four received CRITICAL priority under the prototype risk-scoring rules. These source IPs are dataset addresses, not verified attacker identities.

### 7.5 Campaign validation

| Candidate | Predicted label support | Jaccard | GT coverage |
| --- | ---: | ---: | ---: |
| C1 (XSS → DDoS) | 0% | 0% | 0% |
| C2 (Scanning → Ransomware) | 50% | 50% | 100% |
| C3 (Scanning → Ransomware) | 50% | 50% | 100% |
| C4 (Scanning → Ransomware) | 50% | 50% | 100% |
| **Average** | **37.50%** | **37.50%** | **75.00%** |

Ordered sequence support: **0 of 4**. Exact sequence match: **0 of 4**.

The 75% value is average ground-truth label coverage, not a multi-stage attack detection accuracy. Three candidates have partial label support; none is independently confirmed as a complete ordered attack chain.

### 7.6 Improvement over earlier project versions

| Metric | Original source-target baseline | First actor-centric update | Final refined version |
| --- | ---: | ---: | ---: |
| Total campaigns | 3,330 | 2,576 | 2,576 |
| Multi-stage candidates | 2 | 14 | 4 |
| Average Jaccard | 16.66% | 16.55% | **37.50%** |
| Average GT coverage | 50% | 50% | **75%** |

The first actor-centric update was too permissive. Adding support, progression and target-relationship checks reduced candidate count from 14 to 4 and improved label-set consistency among the selected candidates. Because the candidate sets differ and the evaluation is small, this is not proof of higher end-to-end attack-chain recall or statistically significant superiority.

## 8. Actual campaign investigation example

The following summary uses the recorded result for source `192.168.1.194`, not an invented incident.

| Field | Recorded result |
| --- | --- |
| Source | 192.168.1.194 |
| Predicted sequence | Scanning → Ransomware |
| Analytical stages | Reconnaissance / Discovery → Impact |
| Events | 557 |
| Targets | 3 |
| Mean confidence | 84.5% |
| Risk | 86.06 / 100 (CRITICAL) |
| Available ground-truth evidence | Scanning |
| Validation status | Partial support; ransomware not confirmed. |

**How the metrics are obtained:**

- Predicted labels: `{Scanning, Ransomware}` (two labels).
- Matching GT labels: `{Scanning}` (one label).
- Common labels: `{Scanning}` (one label).
- Label support = 1 / 2 = **50%**.
- Jaccard = 1 / 2 = **50%**.
- GT coverage = 1 / 1 = **100%**.
- Ordered sequence support = **No**; exact match = **No**.

**Analyst interpretation:** The system raises a high-priority candidate based on predicted evidence. The analyst should examine relevant network and endpoint logs to verify the suspected impact stage. Any containment action requires human approval. This recommendation is an illustrative interpretation of the advisory workflow, not a verbatim extracted response field.

## 9. Base paper and related work

**Base paper:** Afrifah et al. (2026), [Multi-stage attack detection in IIoT supply chains using graph neural networks](https://doi.org/10.1007/s10207-026-01340-z).

| Aspect | Afrifah et al. | Proposed AutoSOC |
| --- | --- | --- |
| Dataset | ToN-IoT and Edge-IIoTset | ToN-IoT |
| Models | RF, GCN, GraphSAGE, GAT and fusion approaches | Random Forest (150 trees) |
| Main focus | ATT&CK-inspired stage-aware IIoT detection | Confidence-aware campaign correlation and SOC triage |
| Relationship representation | Learned graph/asset-window representations | Explicit source IP, time and target relationships |
| Operational workflow | Primarily stage classification and forecasting research | Confidence gate, campaign inference, risk scoring, investigation and advisory response |
| Key limitation | Insufficient positive held-out trajectories for forecasting evaluation | Limited campaign-level label support and zero confirmed ordered chains |

The papers use different prediction targets, data splits and evaluation protocols. Their metrics must not be treated as a direct performance ranking.

Other related work informing the framework:

| Study | Relevant idea |
| --- | --- |
| [Shaukat et al. (2025)](https://doi.org/10.1109/ACCESS.2025.3607497) | Review of multi-step attack detection. |
| [Gong et al. (2025)](https://doi.org/10.1109/ACCESS.2025.3635053) | Attack-pattern segmentation and stacking ensemble. |
| [Traffic2Chain — Xie et al. (2025)](https://doi.org/10.1109/TIFS.2025.3601396) | Semantic and contextual alert correlation. |
| [LANCE — Lin et al. (2026)](https://doi.org/10.1109/TMLCN.2026.3736372) | LLM/CTI-based correlation and lifecycle prediction. |
| [Ferazza et al. (2026)](https://doi.org/10.1007/s10207-026-01254-w) | MITRE-enriched meta-alerts for campaign reconstruction. |
| [MotifTrace — Chen et al. (2026)](https://doi.org/10.1186/s42400-026-00651-x) | Provenance-graph stage discovery and path reconstruction. |
| [Dinesh et al. (2026)](https://doi.org/10.1109/ACCESS.2026.3732976) | Open-set intrusion detection and uncertainty handling. |

Additional foundations: [Random Forests — Breiman (2001)](https://doi.org/10.1023/A:1010933404324), [MITRE ATT&CK](https://attack.mitre.org/).

## 10. How to run the project

The archived final implementation is a **five-cell Google Colab notebook** (archived as `final_notebook.ipynb`). Use the final refined version rather than the older 14-candidate experiment. The actual notebook filename in the GitHub repository may differ.

### 10.1 Prepare the data

Download the relevant files from the official ToN-IoT source. Place them in the Google Drive directory used by the notebook, or update `BASE_PATH` accordingly:

```text
MyDrive/AutoSOC_Project/
├── train_test_network.csv
├── Network_dataset_1.csv
├── Network_dataset_9.csv
├── Network_dataset_16.csv
├── Network_dataset_18.csv
├── GroundTruth_Network_1.csv
├── GroundTruth_Network_9.csv
├── GroundTruth_Network_16.csv
└── GroundTruth_Network_18.csv
```

Open the final notebook in Google Colab. The first cell mounts Drive and sets the project path:

```python
from google.colab import drive
drive.mount('/content/drive')
BASE_PATH = '/content/drive/MyDrive/AutoSOC_Project'
```

The core third-party packages are `numpy`, `pandas`, `scikit-learn` and `matplotlib`, plus notebook display support from IPython. They are commonly provided by Colab. Install missing packages if needed; exact historical versions were not recorded in the recovered implementation. Conda is not required. Local execution would require adapting the Colab-specific Drive-mount code and paths.

### 10.2 Run the five cells in sequence

| Cell | Task | Main output |
| --- | --- | --- |
| 1 | Preprocessing, Random Forest training and testing | Trained classifier, held-out metrics, feature importance |
| 2 | External prediction and confidence filtering | Threshold comparison, selected malicious events |
| 3 | Actor-centric temporal correlation and campaign inference | Campaigns, candidate multi-stage sequences |
| 4 | ATT&CK context, risk, investigation and response | Campaign investigation report |
| 5 | Offline ground-truth validation and final evaluation | Validation tables, metrics and plots |

Run all cells in order in the same runtime. If the Colab runtime restarts, rerun from Cell 1. Large external files are read in chunks, but event/campaign processing still requires sufficient memory.

### 10.3 Generated outputs

The final archived code saves the following CSVs under `BASE_PATH`:

| Output file | Contents |
| --- | --- |
| `AutoSOC_UPDATED_Final_Report.csv` | Campaign evidence, risk, investigation and recommended responses. |
| `AutoSOC_UPDATED_GroundTruth_Validation.csv` | Candidate-level ground-truth comparison. |
| `AutoSOC_UPDATED_Final_Metrics.csv` | Final event-level and campaign-level metrics. |

The notebook also displays confusion matrices and a top-ten Random Forest feature-importance plot. Keep the data files out of the repository if redistribution is not permitted or the files are too large; use the official source link instead.

## 11. Limitations and future work

- The held-out split is not asset-disjoint; external agreement remains much lower than held-out accuracy.
- Confidence filtering improves agreement on retained predictions but excludes many records, potentially including real attacks.
- The model uses a fixed numerical feature set and one classifier; probability calibration, PCA and alternative classifier comparisons were not evaluated.
- The correlator is heuristic and source-IP-based; multiple users or devices may share an address, and coordinated multi-source attacks may not be captured as one campaign.
- The four candidates have only partial ground-truth label support; zero complete ordered attack chains are confirmed.
- The risk score is an advisory priority score, not a probability of compromise or standardized vulnerability score.
- The framework is an offline research prototype, not a real-time production SOC, automated containment platform or formally benchmarked low-latency system.

Future work includes probability calibration, asset-disjoint and temporal evaluation, alternative models and feature-selection experiments, window/threshold sensitivity studies, richer host-level and longitudinal evidence, and same-protocol graph-based comparison.

## 12. Conclusion

AutoSOC demonstrates how a Random Forest network detector can be extended into an evidence-aware SOC workflow. The reported classifier reaches 98.74% held-out accuracy, while confidence filtering achieves 93.07% agreement on 41.57% of the external evaluation records. The correlator groups 1,253,175 high-confidence predicted malicious events into 2,576 campaigns and selects four multi-stage candidates for investigation. Ground-truth validation yields 37.50% average Jaccard similarity and 75% average GT coverage, but does not confirm any complete ordered sequence.

**The central achievement is structured candidate generation, prioritization and transparent reporting of supporting evidence and uncertainty — not proven causal attack reconstruction or automatic attack prevention.**
