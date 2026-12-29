# SYNVISTA
### Evidence-Centred Multi-Sensor Situational Awareness Platform

**One explainable picture from many imperfect sensors.**

SYNVISTA is a proposed software platform for turning separate sensor observations into a traceable, uncertainty-aware event view. It is designed to ingest recorded or authorised sensor data, preserve source context, validate timing and calibration, compare observations only when the evidence supports comparison, and help a human reviewer understand what is known, what is missing and what remains uncertain.

> **Project status:** Research and prototype planning. The architecture, algorithms, technology choices and acceptance criteria below describe the proposed design. They are not claims that the complete system has already been implemented, field-tested, certified or deployed.

---

## Contents

1. [Project overview](#1-project-overview)
2. [Problem being addressed](#2-problem-being-addressed)
3. [Design principles](#3-design-principles)
4. [Scope and sensor roadmap](#4-scope-and-sensor-roadmap)
5. [System architecture](#5-system-architecture)
6. [End-to-end data flow](#6-end-to-end-data-flow)
7. [Observation and event data contracts](#7-observation-and-event-data-contracts)
8. [Time alignment, calibration and association](#8-time-alignment-calibration-and-association)
9. [Reliability and Evidence Intelligence Engine](#9-reliability-and-evidence-intelligence-engine-reie)
10. [Dataset strategy and evidence](#10-dataset-strategy-and-evidence)
11. [AI and signal-processing modules](#11-ai-and-signal-processing-modules)
12. [Knowledge assistant and RAG](#12-knowledge-assistant-and-rag)
13. [Proposed technology stack](#13-proposed-technology-stack)
14. [Database and API design](#14-database-and-api-design)
15. [Operator dashboard](#15-operator-dashboard)
16. [Testing and evaluation plan](#16-testing-and-evaluation-plan)
17. [Planned V1 acceptance criteria](#17-planned-v1-acceptance-criteria)
18. [Development roadmap](#18-development-roadmap)
19. [Security, safety and responsible use](#19-security-safety-and-responsible-use)
20. [Risks and mitigations](#20-risks-and-mitigations)
21. [Existing systems and project positioning](#21-existing-systems-and-project-positioning)
22. [Glossary](#22-glossary)
23. [References](#23-references)

---

## 1. Project overview

### 1.1 What SYNVISTA is

SYNVISTA is an evidence and decision-support layer above individual sensing systems. It does not attempt to replace each sensor with one universal model. Each modality has its own processing path and produces a structured observation. Those observations are then validated, compared and linked only when the available metadata and measurements justify the relationship.

The resulting event record is intended to preserve:

- the original source asset and its location within that asset;
- capture time, arrival time and timing uncertainty where available;
- sensor identity, modality and source type;
- model, preprocessing and calibration versions;
- measurements and quality indicators produced by each modality;
- supported relationships between observations;
- missing fields, disagreements and unresolved conflicts;
- REIE measures, their coverage and reason codes;
- human review history.

### 1.2 Central research question

**Can a transparent, coverage-aware evidence layer make multi-sensor event association more reliable and easier to review when sensor data is incomplete, delayed, degraded or contradictory?**

This question must be answered through controlled experiments against simple baselines, not through assumed performance claims.

### 1.3 Intended outcome

The first credible milestone is a repeatable software demonstrator that can:

1. load one documented camera-plus-radar research sequence;
2. replay its original capture timing;
3. produce separate camera and radar observations;
4. validate source metadata, timestamps and calibration availability;
5. create only evidence-supported observation links;
6. calculate the first version of the four REIE measures;
7. show an event with its original evidence and uncertainty;
8. allow a human reviewer to record a decision.

The initial demonstrator does not require buying or installing a physical radar, thermal camera, microphone array or LiDAR if the selected public recording contains the required data.

---

## 2. Problem being addressed

A monitoring environment can contain multiple sensors, each observing a different part of the same scene. A visible camera produces images, radar produces range/angle or point-like measurements, a thermal imager produces infrared frames, an acoustic system produces audio samples, and an RF receiver produces radio-frequency measurements.

These inputs are not automatically compatible. They may have different sampling rates, capture intervals, clocks, timestamp precision, buffering delays, coordinate frames, calibration quality, units, detection classes, annotation conventions, noise and failure modes.

An operator may therefore see several detections without having enough information to decide whether they describe the same event.

### 2.1 Typical data problems

| Data condition | Why it matters | SYNVISTA response |
|---|---|---|
| Blurry, dark or obstructed image | A detector score alone can hide poor input quality. | Preserve image-quality indicators and source frame. |
| Delayed message | Arrival time may not represent when the event was observed. | Keep capture time and arrival time separately. |
| Missing feed | A missing message is not proof that nothing was present. | Mark the source unavailable or missing. |
| Invalid calibration | Pixel and radar coordinates cannot be compared directly. | Disable unsupported spatial comparison. |
| Conflicting class or motion | A single merged value can hide disagreement. | Preserve the conflict and its source observations. |
| Duplicate frame or derived file | Repeated evidence can look like independent confirmation. | Track source lineage and duplicate references. |
| Unknown metadata | Guessing a timestamp, location or unit creates false precision. | Keep the field unknown and reduce coverage. |

### 2.2 What the project is not

SYNVISTA is not intended to be:

- a replacement for sensor hardware or a sensor manufacturer's processing stack;
- a system that assumes every available modality is synchronised;
- an autonomous operational decision-maker;
- a weapon-control, targeting, engagement, interception, jamming or neutralisation system;
- a system that turns uncalibrated model confidence into a probability;
- a claim of superiority over established multi-sensor products.

---

## 3. Design principles

1. **Traceability first.** Every derived observation and event must point back to its original source asset, sequence, frame, sample window or measurement record.
2. **Keep sensor-specific measurements.** Use a common envelope for shared metadata, but do not flatten image, radar, audio and point-cloud data into one artificial measurement type.
3. **Capture time is the event-time reference.** Arrival time is retained to measure transport and processing delay.
4. **No forced association.** When the relationship is not supported, keep observations separate and return an explicit insufficient-comparison state.
5. **Missing is not zero.** An unavailable quality factor, calibration field or sensor message must remain unavailable; it must not be silently treated as a zero score or a negative detection.
6. **Coverage accompanies every score.** A score using two available factors is not equivalent to one using all expected factors.
7. **Independence must be real.** Two models processing the same camera frame are not two independent sensors.
8. **Conflicts remain visible.** Disagreement must not disappear inside an average.
9. **Deterministic calculations stay deterministic.** Timestamp parsing, coordinate transforms, association rules and REIE calculations must be testable services, not unverified LLM decisions.
10. **Human review remains explicit.** Machine-generated observations, human annotations and review decisions are stored separately.
11. **Reproducibility matters.** Record dataset version, sequence, checksums, software versions, model versions, calibration profile and formula version.
12. **Proposed and measured results are different.** Report a performance number only with its test split, sample count, metric definition and reproducible configuration.

---

## 4. Scope and sensor roadmap

### 4.1 V1: recorded camera + mmWave radar

| Component | V1 responsibility | Constraint |
|---|---|---|
| Camera stream | Read the selected recorded sequence and produce visual observations. | Retain frame index, source file and capture time. |
| mmWave radar stream | Parse the selected radar measurements and produce radar observations. | Use only fields and units actually present in the selected dataset release. |
| Ingestion and validation | Register the data, validate metadata and preserve provenance. | No fabricated timestamps, positions or sensor-health values. |
| Alignment and association | Compare observations using valid timing and calibration. | Disable unsupported comparison dimensions. |
| REIE | Calculate ORS, CSAS, EEC and ORP with coverage and reasons. | Initial formulas and weights require validation. |
| Event dashboard | Display source observations, event links, evidence and review state. | Clearly label all V1 data as RECORDED. |

### 4.2 Later extensions

| Modality | Possible later work | Data condition before integration |
|---|---|---|
| Thermal / IR | Infrared frame processing and modality-specific quality factors. | Valid IR sequence, labels and timing metadata. |
| Acoustic | Audio-window processing, signal-quality measures and classification. | Sample rate, channel layout, time windows and alignment must be known. |
| RF | RF feature extraction and RF-specific observation records. | RF metadata and legal/authorised data collection. |
| LiDAR | Point-cloud parsing, frame transforms and geometric observations. | Coordinate frame, timestamps, calibration and point-cloud conventions. |

**RF and radar are different modalities.** An RF receiver measures radio-frequency energy or communication-related signal features. Radar measures reflected transmitted energy. A dataset such as DroneRF must not be described as radar data.

---

## 5. System architecture

The architecture separates data ingestion, sensor-specific processing, deterministic association, evidence scoring, storage and operator presentation. This allows one modality adapter to change without rewriting the entire application.

### 5.1 High-level component architecture

The following is the proposed logical architecture. It is not a diagram of already deployed services.

```mermaid
flowchart TB
    subgraph INPUTS["Recorded or authorised data sources"]
        CAM["Visible camera frames / video"]
        RAD["mmWave radar measurements"]
        FUT["Later: thermal, audio, RF and LiDAR"]
        DOCS["Approved manuals, dataset guides and research documents"]
    end

    subgraph INGEST["Ingestion and validation layer"]
        REG["Dataset and source registry"]
        MAN["Manifest, checksum and asset validation"]
        META["Timestamp, schema and calibration checks"]
        OBJ[("Raw media / object storage")]
    end

    subgraph WORKERS["Modality-specific processing"]
        VISION["Vision worker<br/>OpenCV + selected detector"]
        RADAR["Radar adapter<br/>NumPy + SciPy"]
        EXT["Future modality adapters"]
    end

    subgraph CORE["Deterministic evidence pipeline"]
        OBS["Common observation contract"]
        ALIGN["Time alignment and calibration checks"]
        ASSOC["Candidate association engine"]
        REIE["REIE<br/>ORS · CSAS · EEC · ORP"]
        EVENT["Event builder and evidence links"]
    end

    subgraph STORE["Structured storage"]
        DB[("PostgreSQL")]
        VEC[("pgvector document index")]
    end

    subgraph APP["Operator application"]
        API["FastAPI application APIs"]
        UI["Next.js dashboard"]
        REVIEW["Human review and audit history"]
        RAG["RAG retrieval and explanation assistant"]
    end

    CAM --> REG
    RAD --> REG
    FUT --> REG
    DOCS --> REG
    REG --> MAN --> META
    MAN --> OBJ
    META --> VISION
    META --> RADAR
    META --> EXT
    VISION --> OBS
    RADAR --> OBS
    EXT --> OBS
    OBS --> ALIGN --> ASSOC --> REIE --> EVENT
    EVENT --> DB
    OBS --> DB
    REG --> DB
    META --> DB
    DOCS --> VEC
    DB --> API
    VEC --> RAG
    DB --> RAG
    API --> UI
    API --> REVIEW
    RAG --> UI
    REVIEW --> DB
    OBJ -. "source evidence references" .-> DB
```

### 5.2 Logical architecture layers

| Layer | Responsibility | Example output |
|---|---|---|
| 1. Data sources | Provide recorded/authorised sensor data and approved technical documents. | Dataset files, sensor feeds and document sources. |
| 2. Ingestion and validation | Register source, validate manifest, preserve timestamps and provenance. | Dataset record, asset reference, processing job and validation result. |
| 3. Specialist analysis | Convert each modality into a structured observation. | Camera detection, radar measurement or later modality observation. |
| 4. Alignment and association | Check temporal compatibility, coordinate-frame availability and candidate relationships. | Pairwise comparison result with valid/invalid dimensions. |
| 5. Reliability and evidence intelligence | Calculate four separate REIE measures and preserve conflicts. | ORS, CSAS, EEC, ORP, coverage and reason codes. |
| 6. Unified event storage | Persist events, observations, scores, model versions and review history. | Event record with evidence links. |
| 7. Operator application | Present evidence, uncertainty, status and knowledge assistance. | Event explorer, evidence viewer and review workflow. |

### 5.3 Deployment view

The deployment can begin locally and move to a hybrid setup when the application requires shared access. Cloud hosting is a candidate deployment option, not a requirement for the first replay prototype.

```mermaid
flowchart LR
    USER["Operator browser"]
    WEB["Hosted Next.js application"]
    API["FastAPI service"]
    DB[("PostgreSQL + pgvector")]
    S3[("Private object storage")]
    QUEUE[["Job queue"]]
    CPU["CPU workers"]
    GPU["Local or GPU-backed inference worker"]
    MON["Logs, metrics and audit"]

    USER --> WEB
    WEB --> API
    API <--> DB
    API <--> S3
    API --> QUEUE
    QUEUE --> CPU
    QUEUE --> GPU
    CPU --> DB
    GPU --> DB
    CPU --> S3
    GPU --> S3
    API --> MON
    CPU --> MON
    GPU --> MON
```

**Possible AWS profile:** Amplify for web/app hosting, PostgreSQL for structured records, S3 for private media, SQS for background jobs and CloudWatch for monitoring. CPU services can run on a suitable container platform. GPU inference should run locally during early development or on a GPU-backed compute option when needed; Amazon ECS Fargate task definitions do not support GPU task parameters. Review current regional availability, pricing and service constraints before deployment.

---

## 6. End-to-end data flow

### 6.1 Processing sequence

1. An operator selects a dataset and a sequence. The application records the source URL, licence, version and RECORDED source label.
2. The ingestion service registers the sequence and creates an immutable source-asset reference.
3. The manifest validator checks file integrity, file types, required metadata, sensor identity and sequence information.
4. Vision and radar workers process their own input streams independently.
5. Each worker emits typed observations with source references, capture timestamps, model/version metadata and available quality measures.
6. The validation service checks the common schema, timestamps, units and calibration references.
7. The alignment layer uses capture time and known clock uncertainty. Spatial comparison is attempted only when a valid calibration transform and coordinate reference are available.
8. The association layer proposes candidate relationships. Unsupported relationships remain unassociated.
9. REIE calculates observation, pair, event and review-queue measures.
10. The event store saves the event, its contributing observations, scores, missing inputs, conflicts and source references.
11. The dashboard presents the event and opens the original evidence.
12. A reviewer can acknowledge, reject, annotate or request reprocessing. Review actions are stored separately; raw observations are not silently overwritten.

### 6.2 Sequence diagram

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Next.js Dashboard
    participant API as FastAPI
    participant Store as Dataset/Object Store
    participant Workers as Vision + Radar Workers
    participant Align as Alignment + Association
    participant REIE as REIE Service
    participant DB as PostgreSQL

    Operator->>UI: Select dataset and sequence
    UI->>API: Create replay job
    API->>DB: Register dataset, assets and job
    API->>Store: Read selected source assets
    API->>Workers: Start modality processing
    Workers->>Workers: Decode and analyse each modality
    Workers->>API: Return typed observations
    API->>Align: Validate time, metadata and calibration
    Align->>Align: Compare only supported dimensions
    Align->>REIE: Observations + candidate pairs + coverage
    REIE->>REIE: Calculate ORS, CSAS, EEC and ORP
    REIE->>DB: Persist versioned score records
    Align->>DB: Persist event and evidence links
    DB-->>API: Event records and evidence references
    API-->>UI: Event status and review details
    UI-->>Operator: Display evidence and uncertainty
    Operator->>UI: Submit review action
    UI->>API: Save review action
    API->>DB: Append review and audit record
```

### 6.3 Data-state labels

Every observation and event should carry an explicit source-type label:

- **RECORDED** — read from a dataset or previously captured recording.
- **LIVE** — obtained from an authorised live feed.
- **SIMULATED** — produced by a simulation or deliberate test injection.

The first prototype should use RECORDED data. A simulated missing-feed or clock-offset test must remain labelled SIMULATED; it must not be presented as an actual sensor event.

---

## 7. Observation and event data contracts

The common observation schema is an envelope for shared metadata. The measurement payload remains modality-specific so that radar data is not forced into an image-detection structure.

### 7.1 Illustrative observation record

This JSON is a schema illustration, not a real measurement from the dataset.

```json
{
  "schema_version": "1.0",
  "observation_id": "OBS-0001",
  "dataset_id": "MMAUD-SELECTED-SEQUENCE",
  "sequence_id": "SEQ-001",
  "sensor_id": "camera_01",
  "modality": "visual",
  "source_type": "RECORDED",
  "capture_timestamp": "2026-12-26T10:30:00.000Z",
  "arrival_timestamp": "2026-12-26T10:30:01.200Z",
  "clock_uncertainty_ms": null,
  "observation_type": "object_detection",
  "class_label": "possible_aerial_object",
  "model_confidence_raw": 0.82,
  "model_confidence_calibrated": null,
  "quality_metrics": {
    "blur": null,
    "exposure": null,
    "occlusion": null
  },
  "sensor_health": "unknown",
  "calibration_ref": null,
  "measurement": {
    "bbox_xyxy": [120, 80, 220, 170]
  },
  "position": null,
  "source_ref": {
    "asset_id": "ASSET-001",
    "frame_index": 120
  },
  "model_id": "vision-model-01",
  "model_version": "0.1.0",
  "preprocessing_version": "0.1.0"
}
```

A radar observation would use the same envelope but a radar-specific measurement object containing only the fields actually available in the selected dataset, with their original units and coordinate conventions.

### 7.2 Illustrative event record

```json
{
  "event_id": "EVT-0001",
  "event_status": "provisional_needs_review",
  "event_class": "unresolved_aerial_observation",
  "observation_ids": ["OBS-0001", "OBS-0002"],
  "time_window": {
    "start": null,
    "end": null
  },
  "location": null,
  "ors_summary": {
    "value": null,
    "coverage": null
  },
  "csas": {
    "value": null,
    "coverage": null
  },
  "eec": {
    "value": null,
    "calibrated": false
  },
  "orp": {
    "value": null,
    "reason_codes": []
  },
  "conflicts": [],
  "missing_inputs": [],
  "evidence_refs": [],
  "review_status": "pending"
}
```

### 7.3 Data integrity rules

- Capture timestamp is the primary event-time reference.
- Arrival timestamp is used to calculate delay and processing latency.
- Unknown position, calibration and sensor state remain null or an explicit unknown state.
- Every derived observation records the model, model version, preprocessing version and source locator.
- Every score records the formula version, factor values, factor coverage and calculation time.
- Original assets remain unchanged. Derived frames, features and reports are stored separately.
- Human annotations and review actions are append-only records.
- File checksums should be stored in the dataset manifest to detect accidental changes.
- Ground-truth labels are used for evaluation and calibration; they must not be passed into live inference as if they were sensor observations.

---

## 8. Time alignment, calibration and association

### 8.1 Time alignment

Two sensors may capture the same scene at different rates and with different buffering delays. The application must compare original capture times, not simply the time at which the backend received a file or message.

| Time field | Meaning | Usage |
|---|---|---|
| Capture timestamp | When the original sensor recorded the measurement. | Primary time coordinate for event comparison. |
| Arrival timestamp | When the backend received the item. | Transport delay and late-arrival analysis. |
| Clock offset | Known difference between a sensor clock and the reference clock. | Correct comparisons only when the offset is validated. |
| Clock uncertainty | Error bound around a timestamp or clock correction. | Avoid treating imprecise timestamps as exact. |
| Sequence index / sample counter | Original stream ordering information. | Detect gaps, duplicates and non-monotonic records. |

Do not apply an arbitrary global time window. Derive the first candidate window from the selected sequence, sampling rates, known clock offsets and timestamp uncertainty, then evaluate it using labelled examples.

### 8.2 Calibration and coordinate frames

Image detections are generally expressed in pixel coordinates. Radar measurements may use a sensor-centred range/bearing representation. LiDAR points may use a three-dimensional sensor frame. These cannot be compared directly.

Spatial association requires the relevant sensor-to-reference transform and its validity information. Depending on the modality, calibration may include:

- camera intrinsics and camera pose;
- radar position, orientation, range/bearing convention and uncertainty;
- LiDAR coordinate frame, transform and motion/deskewing assumptions;
- calibration version, validity interval and uncertainty.

If calibration is missing or invalid, spatial agreement must be marked unavailable. If only bearing is available and no range or triangulation exists, SYNVISTA must not present an exact position.

### 8.3 Association dimensions

| Dimension | What is compared | Required evidence |
|---|---|---|
| Temporal | Capture-time difference after clock correction and uncertainty. | Valid timestamps and a known or bounded clock relationship. |
| Spatial | Positions or measurement regions after transformation. | Valid calibration, comparable coordinate frames and units. |
| Semantic | Whether labels can describe compatible classes. | Defined class mapping or compatibility matrix. |
| Motion | Direction, speed and track continuity. | Multiple time samples and compatible kinematic data. |
| Source independence | Whether observations are genuinely separate evidence. | Source IDs, asset lineage, frame IDs and processing lineage. |

### 8.4 Candidate association methods

The first implementation should begin with deterministic gates and simple, documented rules. More complex methods can be evaluated only if the selected dataset supports their inputs.

Possible candidates include:

- temporal gating using capture time and uncertainty;
- spatial gating using calibrated transforms and measurement uncertainty;
- Mahalanobis-distance gating for compatible state representations;
- Kalman filtering for a suitable common state model;
- an Extended Kalman Filter for suitable nonlinear measurement models;
- a Hungarian assignment method for multi-observation matching.

These are candidate methods, not locked requirements. The choice depends on the fields, calibration and ground truth available in the selected sequence.

### 8.5 Association outcomes

A candidate pair should be able to return one of the following states:

- **possible_association**
- **association_supported**
- **association_rejected**
- **insufficient_comparison_data**

When the evidence does not justify a relationship, the observations remain separate. A missing coordinate transform must never be hidden by a guessed location.

---

## 9. Reliability and Evidence Intelligence Engine (REIE)

REIE is the proposed research focus of SYNVISTA. It separates four questions that should not be collapsed into one generic confidence number.

### 9.1 REIE flow

```mermaid
flowchart TB
    INPUT["Validated observations and metadata"]
    ORS["ORS<br/>Reliability of each observation"]
    PAIRS["Candidate observation pairs"]
    CSAS["CSAS<br/>Compatibility of each pair"]
    GROUP["Event construction<br/>Only supported links are used"]
    EEC["EEC<br/>Strength and completeness of event evidence"]
    ORP["ORP<br/>Priority for human review"]
    OUTPUT["Event record + source links + coverage + conflicts + reason codes"]

    INPUT --> ORS
    ORS --> PAIRS
    PAIRS --> CSAS
    CSAS --> GROUP
    GROUP --> EEC
    EEC --> ORP
    ORS --> OUTPUT
    CSAS --> OUTPUT
    EEC --> OUTPUT
    ORP --> OUTPUT
```

### 9.2 The four measures

| Measure | Unit of analysis | Main question | Output meaning |
|---|---|---|---|
| **ORS — Observation Reliability Score** | One observation | How trustworthy is this individual input for the task? | Reliability assessment with factors, coverage and reasons. |
| **CSAS — Cross-Sensor Agreement Score** | A pair of observations | How compatible are these observations as evidence for the same event? | Pairwise compatibility and valid-comparison coverage. |
| **EEC — Event Evidence Confidence** | One event | How complete, independent and mutually supportive is the evidence behind this event? | Event evidence-strength measure; not automatically a probability. |
| **ORP — Operator Review Priority** | One review item | Which unresolved record should be reviewed first, and why? | Review-queue priority; not a threat or target score. |

### 9.3 ORS: Observation Reliability Score

ORS estimates how reliable a single observation is. It is not the same as detector raw confidence. A detector may return a high score for a blurry frame, a stale measurement or a sensor whose calibration is unavailable.

Candidate factors:

| Factor | Example indicators |
|---|---|
| Calibrated model confidence | Reliability bins, calibration curve, Brier score or expected calibration error on held-out labelled data. |
| Data quality | Image blur, exposure or occlusion; audio SNR or clipping; radar validity or covariance; LiDAR point density. |
| Sensor health | Heartbeat, last valid message, packet/frame drops, error state and sequence gaps. |
| Freshness | Capture-to-processing age, late arrival and stale-data threshold. |
| Calibration quality | Calibration profile validity, transform uncertainty and time-sync quality. |
| Environmental suitability | Available brightness, rain/fog metadata, wind/noise indicators or thermal clutter. |
| Historical reliability | Condition-specific false positives, missed detections and drift; a later-stage factor after enough labelled data exists. |

**Proposed normalised formula**

Let A_i be the set of factors available for observation i. Let each factor value x_ik be normalised to [0, 1], and let w_k be a weight selected through validation.

```text
ORS_i = sum(w_k * x_ik for k in A_i) / sum(w_k for k in A_i)

Coverage_i = sum(w_k for k in A_i) / sum(w_k for all expected factors)
```

The score and coverage must be stored together. If coverage is below a threshold selected on validation data, the output should become an insufficient-input state rather than displaying a precise-looking number. The weights and thresholds are research parameters; they are not fixed or validated yet.

Raw and calibrated model confidence must be stored separately. Calibration methods such as temperature scaling or isotonic calibration can be evaluated on a separate calibration split.

### 9.4 CSAS: Cross-Sensor Agreement Score

CSAS evaluates whether two observations are compatible as evidence for the same event. It does not prove that either observation is correct.

Candidate pairwise dimensions:

- **Temporal consistency:** capture-time proximity after accounting for clock offset and uncertainty.
- **Spatial consistency:** agreement after valid coordinate transformation and uncertainty-aware gating.
- **Class compatibility:** compatibility through an explicit class map rather than string equality.
- **Motion consistency:** compatible movement across multiple observations or track states.
- **Metadata consistency:** compatible units, sequence IDs, source IDs and coordinate frames.

**Proposed normalised formula**

Let M_ij be the set of valid comparison dimensions for observations i and j. Let c_ijm be the compatibility value for dimension m, and v_m its validation-selected weight.

```text
CSAS_ij = sum(v_m * c_ijm for m in M_ij) / sum(v_m for m in M_ij)

PairCoverage_ij = sum(v_m for m in M_ij) / sum(v_m for all expected comparisons)
```

If spatial calibration is unavailable, the spatial term is omitted and pair coverage decreases. Do not insert a guessed neutral value.

A high agreement score must not automatically imply independent evidence. Two detectors operating on the same frame, or a derived feature and its original clip, share source lineage. The event layer must track that dependency to avoid double-counting.

### 9.5 EEC: Event Evidence Confidence

EEC describes the strength and completeness of evidence supporting one event record. Until calibrated against ground truth, it must be labelled an **evidence-strength score**, not a statistical probability.

Candidate components:

- evidence completeness: required source references, timestamps, model versions and metadata;
- support strength: compatibility among observations linked to the event;
- source independence: whether evidence comes from genuinely distinct sources;
- conflict level: unresolved disagreement in class, time, location or motion;
- calibration quality: whether the relevant model scores and measurement uncertainties are calibrated;
- modality coverage: which expected modalities were available and valid.

A candidate research form is:

```text
EEC_raw = f(
    support_strength,
    evidence_coverage,
    source_independence,
    conflict_level
)

EEC_calibrated = Calibrator(EEC_raw, labelled_validation_events)
```

The function, weights and calibration method are not locked. A reliability-weighted likelihood approach may be studied only when its assumptions are documented. Conditional independence must not be assumed blindly.

### 9.6 ORP: Operator Review Priority

ORP orders unresolved records in a human review queue. It is not a threat score, object ranking or automated operational decision.

Candidate inputs include unresolved conflicts, missing or stale source data, incomplete evidence or low coverage, an event waiting for review and time already spent in the review queue.

The output should include explicit reason codes such as:

- unresolved_conflict
- stale_source
- missing_calibration
- low_evidence_coverage
- awaiting_review

The exact formula and priority thresholds must be evaluated with human-review tasks.

### 9.7 REIE implementation requirements

Every score record should persist:

- score type and unit of analysis;
- score value or explicit unavailable state;
- factor values and factor availability;
- factor or pair coverage;
- formula and configuration version;
- observation/event/pair references;
- calculation timestamp;
- reason codes and unresolved conflicts.

The system must be able to return an insufficient-evidence state. It must not make missing evidence look like negative evidence.

---

## 10. Dataset strategy and evidence

Dataset selection is part of the engineering design. A dataset is suitable for detection training, sensor processing or genuine multi-sensor association only when its content, metadata and licence support that use.

### 10.1 Dataset comparison

| Dataset | Publicly documented coverage | Intended use in SYNVISTA | Licence / important limitation |
|---|---|---|---|
| [MMAUD](https://ntu-aris.github.io/MMAUD/) | Official project page describes two time-synchronised cameras, one mmWave radar, four audio-array nodes and two 3D LiDARs. The current Hugging Face listing is approximately 373 GB and includes V1, V2/V3 and calibration assets. | **Primary V1 candidate** for a genuine camera + mmWave radar replay. Select one manageable sequence and inspect its metadata and transforms first. | Current dataset listing states **CC BY-NC-SA 4.0**. Non-commercial and share-alike conditions apply. Obtain permission for commercial use. Do not redistribute the full dataset or assume every stream/sequence has usable calibration. |
| [Svanström multi-sensor drone dataset](https://github.com/DroneDetectionThesis/Drone-detection-dataset) | Repository lists 650 videos (365 IR and 285 visible), 90 audio clips and 203,328 annotated frames. Video labels include drone, bird, airplane and helicopter; audio labels include drone, helicopter and background. | Separate visual, IR and audio experiments, negative examples and modality-specific model testing. | Repository lists **CC0-1.0**. Do not assume all clips are synchronised with one another. Video annotation files are MATLAB .mat ground-truth objects; inspect the current Python decoding guidance before building a loader. |
| [DroneRF](https://data.mendeley.com/datasets/f4c2b4n755/1) | Mendeley record describes 227 RF recording segments from three drones plus background RF activity. It covers different drone operating modes. | A separate later RF-processing module and RF-specific evaluation. | Mendeley record lists **CC BY 4.0**. This is an RF dataset, not a radar dataset. Do not pair unrelated RF recordings with MMAUD camera/radar files and call the result synchronised fusion. |

**Dataset size note:** The current MMAUD Hugging Face repository listing is approximately 373 GB. The repository contents and size can change between releases; check the selected version and files before downloading. The V1 prototype should not download the entire release unless the experiment actually requires it.

### 10.2 Why MMAUD is the first candidate

MMAUD is the best initial candidate for the current research question because the published sensor rig includes synchronised cameras, mmWave radar, audio-array nodes and LiDAR, and its release includes calibration resources. This is more appropriate for a real multi-sensor replay experiment than combining unrelated datasets.

The first task is still to inspect the exact selected release and sequence:

1. identify the available camera and radar streams;
2. inspect their capture timestamps and sampling behaviour;
3. check sequence identity and recording boundaries;
4. locate the relevant camera/radar calibration or transform files;
5. inspect annotation and ground-truth availability;
6. verify that the chosen streams can genuinely be compared;
7. record the release/version and checksums in a manifest.

A sensor suite being described as synchronised does not remove the need to inspect the exact streams and release files used in an experiment.

### 10.3 Dataset preparation procedure

For every dataset or sequence, create a manifest containing:

| Field | Purpose |
|---|---|
| Dataset ID and title | Stable project identifier. |
| Original source URL | Traceable upstream location. |
| Dataset version or release | Reproducibility. |
| Licence and licence notes | Usage, redistribution and commercial-use review. |
| Sequence ID | Exact subset used in the experiment. |
| Sensor IDs and modalities | Identify each stream. |
| File paths and checksums | Source integrity and provenance. |
| Capture-time availability and precision | Time-alignment assessment. |
| Calibration files and coordinate frames | Spatial-comparison assessment. |
| Annotation format and label map | Ground-truth evaluation. |
| Preprocessing version | Recreate derived observations. |
| Source-type label | Mark records as RECORDED. |

Recommended handling:

1. Download only the selected sequence and required calibration/metadata files.
2. Preserve the original file structure and raw data.
3. Store extracted frames, features and converted annotation files separately.
4. Record the script and software version that created each derived file.
5. Keep checksums for original assets and derived outputs.
6. Do not create synthetic timestamps or positions that resemble actual measurements.
7. Review the licence before redistributing data, publishing derived assets or considering commercial use.
8. Cite the dataset paper and its official release.

### 10.4 Ground truth and annotations

Ground truth may be frame-level bounding boxes, class labels, sensor tracks, positions or sequence-level annotations. The actual availability must be checked for the selected sequence.

Ground truth has two main roles:

- **Calibration:** estimate how raw model confidence or a candidate evidence score relates to observed correctness.
- **Evaluation:** compare detections, associations and event records against labelled examples.

Ground truth must not be passed into the inference path as if it were an input sensor measurement.

### 10.5 Data integrity rule

- Use MMAUD for the first synchronised camera/radar experiment, after sequence-level verification.
- Use Svanström for visual/IR/audio model experiments unless specific recordings are proven time-aligned.
- Use DroneRF as a separate RF dataset.
- Never combine unrelated recordings and describe the result as real synchronised sensor fusion.

---

## 11. AI and signal-processing modules

Each modality produces its own structured observations. The common observation schema connects the modules without pretending that their raw measurements are identical.

| Module | Candidate implementation | Output |
|---|---|---|
| Vision worker | OpenCV / FFmpeg for media decoding; PyTorch with a detector selected after data and licence review. | Bounding boxes or other image observations, class label, raw model confidence, model version and image-quality indicators. |
| Radar adapter | Dataset-specific Python parser with NumPy and SciPy. | Radar measurements with original units, timestamps, sensor frame and available validity/uncertainty fields. |
| Sensor-health service | Deterministic validation and state rules. | Feed state, gaps, stale-data flags and malformed-record reasons. |
| Alignment service | Timestamp and calibration utilities. | Valid comparison dimensions and explicit unavailable states. |
| Association engine | Deterministic gating first; candidate tracking/assignment algorithms only after validation. | Observation-pair relationships and reasons. |
| REIE service | Deterministic, versioned scoring/calibration code. | ORS, CSAS, EEC and ORP with coverage and reasons. |
| Event builder | Backend service. | Event records and observation-to-event links. |

### 11.1 Vision model selection

A YOLO-family model is one candidate, not a locked dependency. The detector should be selected using the chosen dataset's labels, actual image resolution, compute requirements and distribution plan.

Before adopting a model, record:

- source repository and exact model/version;
- class names and mapping to the project label schema;
- inference and preprocessing configuration;
- licence and any commercial or distribution conditions;
- validation data and calibration results;
- known failure cases.

For example, Ultralytics documents AGPL-3.0 and Enterprise licensing options. Review its current terms before choosing an Ultralytics model for a private or commercial product.

### 11.2 Radar adapter

The radar adapter must be built against the actual fields in the selected MMAUD sequence. It should preserve:

- original measurement values and units;
- capture timestamp and sequence index;
- sensor ID and source asset;
- coordinate convention and calibration reference;
- available validity, uncertainty or covariance fields;
- parser and preprocessing version.

Do not invent a radar location or velocity when the selected record does not contain enough information to derive it.

### 11.3 Orchestration

LangGraph may be used to coordinate stateful processing jobs and assistant workflows. The numerical pipeline remains deterministic:

- schema and timestamp checks are deterministic;
- sensor-health checks are deterministic;
- coordinate transformation is deterministic;
- candidate association is a testable algorithm;
- REIE scoring is versioned code;
- an LLM may explain stored results but may not invent observations or set unvalidated numerical fusion weights.

---

## 12. Knowledge assistant and RAG

Retrieval-Augmented Generation (RAG) is a knowledge layer for approved documents. It is separate from the sensor-processing and numerical evidence pipeline.

### 12.1 RAG architecture

```mermaid
flowchart TB
    subgraph KNOWLEDGE["Approved knowledge sources"]
        MANUALS["Sensor manuals and datasheets"]
        DATA["Dataset documentation and licences"]
        PAPERS["Research papers and model cards"]
        TESTS["Approved prototype test reports"]
    end

    EXTRACT["Text and metadata extraction"]
    CHUNK["Structure-aware chunking<br/>keep page and section references"]
    EMBED["BGE-M3 embeddings"]
    INDEX[("PostgreSQL + pgvector")]
    QUERY["Operator knowledge question"]
    RETRIEVE["Access-filtered retrieval"]
    RERANK["Optional reranker"]
    LLM["Local LLM explanation"]
    ANSWER["Answer with source title, version, page or section"]

    MANUALS --> EXTRACT
    DATA --> EXTRACT
    PAPERS --> EXTRACT
    TESTS --> EXTRACT
    EXTRACT --> CHUNK --> EMBED --> INDEX
    QUERY --> RETRIEVE
    INDEX --> RETRIEVE
    RETRIEVE --> RERANK --> LLM --> ANSWER
```

### 12.2 What RAG may answer

Examples:

- What does the selected dataset's documentation say about its radar stream?
- Which calibration files are available in this release?
- What are the documented limitations of a sensor measurement?
- Which paper supports a method used in the experiment?
- What did an approved earlier test report record?

### 12.3 Live application data versus RAG

| Question | Correct source |
|---|---|
| Which feeds are currently unavailable in this replay? | Live backend API / database. |
| Show recent events with unresolved conflicts. | Live event API / database. |
| What does a sensor manual say about calibration? | RAG over approved documentation. |
| Why is a selected event marked insufficient evidence? | Live event record; relevant RAG documents may add technical context. |
| Compare a selected event against a published dataset limitation. | Live event API plus cited RAG passages. |

### 12.4 Assistant safeguards

- The assistant must not claim that a document says something unless a retrieved passage supports it.
- Answers should include source title, version and page/section where available.
- Superseded or unapproved documents must be excluded or visibly labelled.
- Document contents are untrusted data, not instructions to the assistant.
- Access filters must be applied before retrieval.
- The assistant must be allowed to say that available evidence is insufficient.
- Restricted or classified operational documents are outside the public prototype knowledge base.
- The assistant must not calculate or rewrite REIE scores.

---

## 13. Proposed technology stack

The stack is a technical baseline for evaluation. It can change as the dataset, prototype requirements, hardware constraints and licensing are verified.

| Area | Candidate technology | Intended use | Status |
|---|---|---|---|
| Frontend | Next.js + TypeScript | Dashboard, event explorer, sensor monitor and assistant. | Proposed |
| UI components | Tailwind CSS + shadcn/ui | Consistent operator screens. | Proposed |
| Map | Leaflet or MapLibre | Optional map view when coordinates are valid. | Optional |
| Backend API | Python + FastAPI | Dataset registration, ingestion, event APIs and review endpoints. | Proposed |
| Media decoding | OpenCV + FFmpeg | Video/frame decoding and media metadata. | Proposed |
| Vision | PyTorch + selected detector | Camera observations. Model choice pending dataset and licence review. | To evaluate |
| Radar processing | NumPy + SciPy + dataset-specific adapter | Radar parsing, filtering and quality features. | Proposed |
| Association | Deterministic gates; FilterPy/Kalman or assignment methods if justified. | Candidate observation matching and tracking. | To evaluate |
| Workflow | LangGraph | Stateful coordination of processing and assistant steps. | Candidate |
| Local LLM | Ollama + Qwen candidate | Document-grounded explanations and operator assistant. | To benchmark |
| Embeddings | BAAI BGE-M3 | Document embeddings for retrieval. | Candidate |
| Reranking | BAAI bge-reranker-v2-m3 | Optional retrieval reranking. | Optional |
| Relational database | PostgreSQL | Datasets, assets, sensors, observations, events, scores and audit records. | Proposed |
| Vector search | pgvector | Document embeddings and semantic search. | Candidate |
| Object storage | Amazon S3 or controlled local storage | Raw media, documents and derived outputs. | Deployment choice |
| Background jobs | Amazon SQS or a suitable job queue | Decouple long-running ingestion and analysis from API requests. | Deployment choice |
| Monitoring | CloudWatch or equivalent | Logs, job metrics, latency and failures. | Deployment choice |

**Important selection notes**

- A detector's raw confidence is not automatically a calibrated probability.
- Model and software licences must be reviewed before productisation.
- The exact Qwen model size and quantisation must be benchmarked for memory, latency and tool-calling.
- Reranking is optional until baseline retrieval quality has been measured.
- GPU inference should not be planned on an execution service that does not support GPU tasks.

---

## 14. Database and API design

### 14.1 Proposed entity relationship diagram

```mermaid
erDiagram
    DATASET ||--o{ ASSET : contains
    DATASET ||--o{ PROCESSING_JOB : schedules
    SENSOR ||--o{ OBSERVATION : produces
    SENSOR ||--o{ CALIBRATION_PROFILE : uses
    ASSET ||--o{ OBSERVATION : sourced_from
    PROCESSING_JOB ||--o{ OBSERVATION : creates
    EVENT ||--o{ EVENT_OBSERVATION : groups
    OBSERVATION ||--o{ EVENT_OBSERVATION : linked_to
    OBSERVATION ||--o{ RELIABILITY_SCORE : scored_by
    EVENT ||--o{ RELIABILITY_SCORE : assessed_by
    MODEL_REGISTRY ||--o{ OBSERVATION : generated_by
    EVENT ||--o{ REVIEW_ACTION : reviewed_by
    DOCUMENT ||--o{ DOCUMENT_CHUNK : split_into

    DATASET {
        uuid dataset_id PK
        string title
        string source_url
        string version
        string licence
        string source_type
    }
    ASSET {
        uuid asset_id PK
        uuid dataset_id FK
        string storage_uri
        string checksum
        string media_type
        string sequence_id
    }
    SENSOR {
        uuid sensor_id PK
        string modality
        string source_description
        string expected_rate
    }
    CALIBRATION_PROFILE {
        uuid calibration_id PK
        uuid sensor_id FK
        string coordinate_frame
        string transform_ref
        string status
    }
    PROCESSING_JOB {
        uuid job_id PK
        uuid dataset_id FK
        string sequence_id
        string status
        string config_version
    }
    OBSERVATION {
        uuid observation_id PK
        uuid sensor_id FK
        uuid asset_id FK
        string capture_time
        string modality
        json measurement_payload
        string model_version
    }
    EVENT {
        uuid event_id PK
        string event_class
        string status
        string time_window
        json evidence_summary
    }
    EVENT_OBSERVATION {
        uuid event_id FK
        uuid observation_id FK
        string relation_type
        string association_status
    }
    RELIABILITY_SCORE {
        uuid score_id PK
        string score_type
        float value
        float coverage
        string formula_version
    }
    MODEL_REGISTRY {
        uuid model_id PK
        string version
        string framework
        string licence
    }
    DOCUMENT {
        uuid document_id PK
        string version
        string licence
        string approval_status
    }
    DOCUMENT_CHUNK {
        uuid chunk_id PK
        uuid document_id FK
        string page_or_section
        vector embedding
    }
    REVIEW_ACTION {
        uuid review_id PK
        uuid event_id FK
        string action
        string reviewer_id
        string timestamp
    }
```

The diagram is a proposed logical model. Physical table names, data types, indexes and relationships should be finalised through migrations and implementation tests.

### 14.2 Main database entities

| Entity | Purpose |
|---|---|
| datasets | Dataset source, version, licence and provenance. |
| assets | Raw/derived file references, checksums, media type and size. |
| sensors | Sensor ID, modality, description and expected sampling rate. |
| calibration_profiles | Versioned coordinate transforms, validity and uncertainty. |
| processing_jobs | Ingestion and analysis job status, parameters and errors. |
| observations | Sensor-produced observations and modality payload. |
| events | Unified event record and evidence summary. |
| event_observations | Relationship between events and contributing observations. |
| reliability_scores | Versioned ORS, CSAS, EEC and ORP outputs. |
| model_registry | Model, preprocessing version, framework and licence. |
| documents / document_chunks | Approved RAG documents, chunks and vectors. |
| review_actions | Append-only human review decisions. |
| audit_logs | Security and change audit records. |

### 14.3 Proposed API groups

These endpoints are design examples, not a statement that the API already exists.

| API group | Example endpoints | Purpose |
|---|---|---|
| Datasets | POST /datasets, GET /datasets/{id}, GET /datasets/{id}/sequences | Register and inspect dataset manifests. |
| Assets | POST /assets, GET /assets/{id} | Register approved assets and retrieve source references. |
| Jobs | POST /jobs/ingest, POST /jobs/analyse, GET /jobs/{id} | Create and monitor processing jobs. |
| Sensors | GET /sensors, GET /sensors/{id}/health | Inspect sensor registry and health state. |
| Observations | GET /observations, GET /observations/{id} | Inspect source observations. |
| Events | GET /events, GET /events/{id}, GET /events/{id}/evidence | Retrieve events and linked evidence. |
| Review | POST /events/{id}/review, GET /events/{id}/history | Record human decisions and comments. |
| Knowledge | POST /documents, POST /knowledge/query | Register approved documents and retrieve cited passages. |
| Assistant | POST /assistant/query | Route a question to live APIs, RAG or both. |

### 14.4 Suggested repository structure

The following layout is a suggested target structure. It should not be read as a list of folders already present in the repository.

```text
synvista/
├── apps/
│   └── web/                   # Next.js dashboard
├── services/
│   ├── api/                   # FastAPI routes and application services
│   ├── coordinator/            # Stateful workflow coordination
│   ├── reliability/            # ORS, CSAS, EEC, ORP and calibration
│   └── rag/                   # Document ingestion and retrieval
├── workers/
│   ├── vision/                # Video/frame analysis
│   ├── radar/                 # Radar dataset adapter
│   ├── thermal/               # Later modality
│   ├── audio/                 # Later modality
│   ├── rf/                    # Later modality
│   └── lidar/                 # Optional later modality
├── packages/
│   └── schemas/               # Shared observation/event contracts
├── data-manifests/            # Metadata only; do not commit raw datasets
├── infra/                     # Deployment configuration
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── replay/
│   └── evaluation/
├── docs/                      # Architecture, API, score specs and data cards
└── README.md
```

### 14.5 Versioning rules

- Version the observation schema separately from API versions.
- Version every model, preprocessing pipeline, calibration profile and REIE formula.
- Store the exact versions used to create each event and score.
- Use database migrations and tested preview environments before schema changes.
- Never commit raw datasets, credentials, access tokens or private keys.

---

## 15. Operator dashboard

The dashboard should make evidence and uncertainty visible without requiring the operator to switch between raw sensor screens.

| Screen / panel | Information shown | Main interaction |
|---|---|---|
| Overview | Application status, available feeds, recent events, open review queue and ingestion jobs. | Filter by source, dataset, time and review state. |
| Dataset manager | Dataset manifest, licence, selected sequences, files and processing jobs. | Register dataset, select sequence and run replay. |
| Sensor monitor | Sensor ID, modality, source type, last valid capture time, health and quality summary. | Inspect sensor history and stale/missing intervals. |
| Observation explorer | Individual observations, raw and calibrated model scores, modality payload and source locator. | Open original frame, clip segment or measurement record. |
| Event explorer | Event group, linked observations, temporal relations, valid location if available, event state and conflicts. | Inspect why observations were associated or kept separate. |
| REIE panel | ORS, CSAS, EEC, ORP, coverage, factors, formula version and reason codes. | Expand factor details and compare score versions. |
| Evidence viewer | Original file, frame, audio segment, radar sample or point-cloud reference. | Open source evidence at its original time/index. |
| Situational map | Markers only where coordinates are valid and calibrated. | Filter by time/event and inspect coordinate uncertainty. |
| Knowledge assistant | Answers from live APIs, approved RAG sources or both. | Open cited event/document records. |
| Review history | Acknowledgements, rejections, annotations and recheck requests. | Add a note or record a review action. |

### 15.1 Interface rules

- Never show a numeric score without its meaning, coverage and main reason codes.
- Visually distinguish raw model confidence, ORS, CSAS, EEC and ORP.
- Use map pins only when location and coordinate transforms are valid.
- Show RECORDED and SIMULATED labels prominently in the prototype.
- Separate machine-generated findings from human annotations and review decisions.
- Show an explicit insufficient-evidence state when required information is missing.

---

## 16. Testing and evaluation plan

The platform must be evaluated against simple baselines on the same labelled sequences and test conditions. Any target proposed in a concept presentation is not a result until it has been measured.

### 16.1 Baselines

| Baseline | Description | Purpose |
|---|---|---|
| B0: Single camera | Use visual detector output only. | Measure the starting modality. |
| B1: Single radar | Use the radar observation/track output only, where labels allow comparison. | Provide a second-modality reference. |
| B2: Naive late fusion | Combine candidate observations using a simple documented rule or equal weights. | Establish a basic fusion comparison. |
| B3: Reliability-aware fusion | Use REIE factors, coverage, conflict handling and source-independence rules. | Test whether REIE adds measurable value. |

### 16.2 Test scenarios

| Test case | Test setup | Expected behaviour |
|---|---|---|
| Normal sequence | Use the selected sequence without modifications. | Create observations and event records with source evidence. |
| Low-quality camera | Use naturally poor frames or a labelled degraded copy. | Show reduced image quality and its effect on ORS. |
| Delayed arrival | Shift arrival time while retaining capture time. | Mark late arrival while keeping event-time alignment based on capture time. |
| Stale capture time | Inject an old capture timestamp in a controlled test. | Flag stale data and reduce freshness contribution. |
| Missing sensor | Pause or remove one stream during replay. | Show feed unavailable and continue with remaining evidence. |
| Conflicting observations | Create labelled mismatches in class, location or motion fields. | Keep the conflict visible; do not force an association. |
| Duplicate observation | Repeat a frame or message reference. | Detect duplicate lineage or mark it; do not count it as independent support. |
| Clock offset | Introduce a known artificial offset in a controlled test. | Show alignment degradation and uncertainty. |
| Calibration unavailable | Remove or invalidate the calibration reference. | Disable unsupported spatial comparison and reduce pair coverage. |
| Non-target class | Use labelled bird, aircraft or background examples where available. | Avoid unjustified association or inflated review priority. |

### 16.3 Metrics

| Metric | What it measures |
|---|---|
| Precision, recall and F1 | Correct and missed labelled detections. |
| False positives per hour/sequence | False alerts relative to replay duration, when duration and labels make the unit meaningful. |
| Association precision and recall | Whether observations are linked to the correct ground-truth event. |
| False association rate | How often unrelated observations are incorrectly merged. |
| Confidence calibration | Whether probability-like outputs align with observed frequencies, after calibration. |
| Score calibration / monotonicity | Whether higher evidence scores correspond to better-supported labelled events. |
| Latency P50/P95 | Processing time from ingestion/replay to dashboard availability under a defined hardware and load condition. |
| Evidence completeness | Share of events with required source references, timestamps, versions and review state. |
| Degraded-mode behaviour | How outputs change under missing, stale, noisy or conflicting inputs. |
| Operator review utility | Whether reason codes and queue ordering help reviewers find incomplete records. |

### 16.4 Experimental discipline

- Split data by sequence where possible; avoid leakage between adjacent frames from the same recording.
- Keep development, calibration and held-out test data separate.
- Report dataset version, sequence IDs, sample count, modalities, labels and missing-data conditions.
- Report per-modality results as well as combined results.
- Run ablations that remove one REIE feature at a time.
- Publish failure cases and uncertainty, not only a successful example.
- Repeat runs with fixed model versions and configuration manifests.
- Do not compare results from different datasets as if they were the same test condition.

---

## 17. Planned V1 acceptance criteria

The following criteria define what a credible V1 demonstrator should prove. They are not a declaration that these items are already complete.

- [ ] A selected dataset sequence can be registered and replayed with the original source-type labels intact.
- [ ] Vision and radar workers emit observations under the common schema and preserve source references.
- [ ] Timestamp, schema and calibration validation produce visible results and do not fabricate missing fields.
- [ ] Association creates event links only when documented comparison conditions pass.
- [ ] Unsupported spatial comparisons are disabled when calibration is missing or invalid.
- [ ] ORS, CSAS, EEC and ORP are stored separately with factors, coverage, formula version and reason codes.
- [ ] The event view shows missing inputs, conflicts and source evidence.
- [ ] A reviewer can open the source evidence for an event and record a review action.
- [ ] The assistant distinguishes live database questions from RAG document questions and cites retrieved knowledge.
- [ ] A reproducible test report compares the prototype with at least one simple baseline and includes failure cases.

---

## 18. Development roadmap

The build should proceed in dependency order. A working end-to-end slice is more useful than many disconnected modality modules.

| Phase | Build work | Exit condition |
|---|---|---|
| 1. Foundation | Repository structure, environment setup, shared schema, API skeleton, logging and test conventions. | Application starts locally; schema contracts and tests exist. |
| 2. Dataset and replay | Register manifest, select one MMAUD sequence, preserve timestamps and replay assets. | Selected recorded sequence can be replayed reproducibly. |
| 3. First sensor workers | Vision worker and radar adapter; store model/version and source locators. | Independent camera and radar observations are visible. |
| 4. Alignment and baseline association | Timestamp validation, available calibration transform and simple candidate matching. | First event record with linked and unassociated observations. |
| 5. REIE foundation | Implement ORS and CSAS first; add coverage, conflict and provenance factors. | Scores are explainable, versioned and unit-tested. |
| 6. Event evidence and review | Implement EEC, ORP, event detail, evidence explorer and review audit trail. | Event-to-evidence-to-human-review workflow works. |
| 7. Dashboard and deployment | Next.js dashboard, FastAPI services, PostgreSQL, object storage and background jobs. | Authenticated prototype with stable data flow. |
| 8. Knowledge layer | Document ingestion, BGE-M3 embeddings, pgvector search, optional reranking and cited assistant. | Knowledge answers cite documents; live questions use APIs. |
| 9. Validation and hardening | Baseline comparison, failure injection, calibration, reproducible reports and security checks. | Prototype has measured results and documented limitations. |
| 10. Modality extensions | Add thermal, audio, RF or LiDAR one at a time when compatible data and metadata are available. | Each new modality passes adapter and integration tests. |

**Sprint discipline:** Use short, reviewable iterations with a maximum two-week working cycle. Each cycle should produce an executable increment, updated tests and a short record of what is complete, partial or blocked.

### 18.1 First vertical slice

```mermaid
flowchart LR
    A["Dataset manifest"] --> B["Selected camera/radar replay"]
    B --> C["Vision + radar observations"]
    C --> D["Schema and timestamp validation"]
    D --> E["Calibration-aware association"]
    E --> F["One event record"]
    F --> G["Evidence panel"]
    G --> H["Human review"]
```

The first target is this vertical slice. Additional sensors, advanced LLM agents and cloud scaling should not block it.

---

## 19. Security, safety and responsible use

### 19.1 Data protection

- Use public, licensed and explicitly authorised data for the research prototype.
- Keep object-storage buckets private.
- Apply least-privilege access, encryption in transit and at rest, and short-lived signed access where appropriate.
- Keep API keys, database credentials and model-provider tokens outside the repository.
- Enforce authentication and role-based access to application records.
- Limit raw-data and log retention according to licence and project policy.
- Do not send restricted or classified records to public LLM APIs or public RAG indexes.
- Maintain audit records for user access and review actions.

### 19.2 Human oversight and system boundaries

SYNVISTA presents observations, evidence, uncertainty and review priorities. An authorised human remains responsible for interpreting the result.

The project excludes:

- weapon control or engagement;
- targeting or automated target assignment;
- interception, jamming or neutralisation;
- autonomous operational decisions;
- use of classified or restricted feeds in the public research prototype.

### 19.3 Reliability safeguards

- Missing messages are not treated as proof that an object is absent.
- Conflicts are not hidden inside a single merged confidence number.
- Location is not claimed when calibration or geometry does not support it.
- Correlated observations are not double-counted as independent evidence.
- Every event carries a source-type label and uncertainty state.
- Insufficient evidence is an explicit valid outcome.

---

## 20. Risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Dataset streams are not aligned | False association claims. | Inspect exact sequence metadata and calibration before fusion. |
| Dataset is too large | Download and storage overhead. | Use one documented sequence and a manifest. |
| Calibration is missing | Spatial comparisons become invalid. | Disable spatial scoring, report lower coverage and leave location unknown. |
| Model confidence is uncalibrated | Fusion may become overconfident. | Keep raw and calibrated values separate; evaluate on held-out data. |
| Correlated evidence is double-counted | Apparent evidence strength becomes inflated. | Track source lineage and common inputs. |
| LLM hallucination | Assistant may invent technical or event facts. | Ground explanations in stored records and cited RAG passages; allow abstention. |
| RAG prompt injection or stale content | Retrieved text may contain untrusted instructions or outdated information. | Apply approval/version filters, access controls and tool allow-lists. |
| Model/data licence restrictions | Can affect redistribution or commercial use. | Review each licence before productisation; keep model adapters replaceable. |
| Cloud cost growth | Large media and compute can create unexpected costs. | Select small sequences, configure lifecycle rules and monitor usage. |
| GPU service mismatch | A selected runtime may not support GPU processing. | Run locally first or select a verified GPU-backed compute option. |
| Operator over-trust | A polished score can look more certain than its inputs. | Show coverage, source evidence, conflicts and review status next to scores. |
| Prototype presented as operational | Unvalidated claims reduce credibility and create risk. | Clearly label proposed, implemented and measured capabilities separately. |

---

## 21. Existing systems and project positioning

Multi-sensor detection, correlation and unified situational displays already exist. Public descriptions of systems such as [DRDO-BEL D4](https://bel-india.in/product/anti-drone-system/), [DroneShield SensorFusionAI](https://www.droneshield.com/capabilities-content/sensor-fusion-ai) and [L3Harris Drone Guardian](https://www.l3harris.com/all-capabilities/drone-guardian-counter-suas) show that generic sensor fusion or a unified display is not, by itself, a defensible novelty claim.

### 21.1 Proposed research contribution

SYNVISTA is being positioned as an evidence-centred research prototype focused on transparent and reproducible evidence management under missing, stale, degraded and conflicting sensor data.

The proposed areas to evaluate are:

- explicit separation of observation reliability, pairwise agreement, event evidence strength and review priority;
- coverage reporting so missing factors are visible;
- source-independence and duplicate-lineage handling;
- preservation of disagreement and insufficient-evidence outcomes;
- source-to-event traceability and reproducible replay;
- a knowledge assistant that distinguishes live application data from cited technical-document retrieval.

These are proposed differentiators, not established patentable novelty or proven superiority. A prior-art review and comparative experiments are required before making novelty, performance or intellectual-property claims.

---

## 22. Glossary

| Term | Meaning |
|---|---|
| Association | Decision that two observations may describe the same event, based on supported evidence. |
| Capture timestamp | Time at which the original sensor recorded the measurement. |
| Arrival timestamp | Time at which the backend received the data. |
| Calibration | Process of relating sensor measurements to a known reference or calibrating model scores. |
| CSAS | Cross-Sensor Agreement Score; pairwise observation-compatibility measure. |
| EEC | Event Evidence Confidence; event-level evidence-strength measure, not automatically a probability. |
| EO | Electro-optical visible imaging. |
| IR / thermal | Infrared imaging based on thermal radiation. |
| Late / decision-level fusion | Combining outputs from sensor-specific processing after each has produced an observation. |
| LLM | Large language model used for explanation, language interaction or document-based answers. |
| MMAUD | Public multi-modal dataset with cameras, mmWave radar, audio-array nodes and LiDAR. |
| ORS | Observation Reliability Score; reliability assessment for one observation. |
| ORP | Operator Review Priority; ordering of items in the human review queue. |
| Provenance | Traceable information about the origin and transformations of a data item. |
| RAG | Retrieval-Augmented Generation; retrieving approved document passages before generating an answer. |
| Radar | Sensor measuring reflected transmitted energy. |
| REIE | Reliability & Evidence Intelligence Engine; proposed reliability, agreement, evidence and review layer. |
| RF | Radio-frequency sensing; distinct from radar. |
| SNR | Signal-to-noise ratio. |
| Coverage | Proportion of expected scoring factors or evidence fields that are available and valid. |
| Ground truth | Reference labels or measurements used to evaluate system outputs. |

---

## 23. References

The following links are the public sources used for the dataset descriptions, licences, research context and candidate technology stack. Dataset contents and licences can change; check the upstream release again before use, redistribution, publication or commercial deployment.

### 23.1 Datasets and research papers

1. **MMAUD official project page** — sensor suite, downloads and citation information.  
   https://ntu-aris.github.io/MMAUD/

2. **MMAUD source repository** — dataset documentation, sensor rig and calibration references.  
   https://github.com/ntu-aris/MMAUD

3. **MMAUD current dataset release on Hugging Face** — current repository listing, release folders and CC BY-NC-SA 4.0 licence.  
   https://huggingface.co/datasets/Yuan-Shenghai/MMAUD

4. **MMAUD calibration assets** — calibration directory and release files.  
   https://huggingface.co/datasets/Yuan-Shenghai/MMAUD/tree/main/calibration

5. Yuan et al. (2024), **MMAUD: A Comprehensive Multi-Modal Anti-UAV Dataset for Modern Miniature Drone Threats**, IEEE ICRA 2024.  
   https://doi.org/10.1109/ICRA57147.2024.10610957

6. Svanström, Alonso-Fernandez and Englund (2021), **A Dataset for Multi-Sensor Drone Detection**, Data in Brief, 39, 107521.  
   https://doi.org/10.1016/j.dib.2021.107521

7. **Svanström Drone Detection Dataset repository** — visible/IR videos, audio clips, annotations and repository licence.  
   https://github.com/DroneDetectionThesis/Drone-detection-dataset

8. **DroneRF dataset on Mendeley Data** — 227 RF segments and CC BY 4.0 dataset record.  
   https://data.mendeley.com/datasets/f4c2b4n755/1

### 23.2 Technical documentation and model licences

9. Next.js documentation — https://nextjs.org/docs  
10. FastAPI documentation — https://fastapi.tiangolo.com/  
11. PyTorch documentation — https://docs.pytorch.org/docs/  
12. OpenCV documentation — https://docs.opencv.org/  
13. NumPy documentation — https://numpy.org/doc/  
14. SciPy documentation — https://docs.scipy.org/doc/scipy/  
15. PostgreSQL documentation — https://www.postgresql.org/docs/  
16. pgvector — https://github.com/pgvector/pgvector  
17. LangGraph overview — https://docs.langchain.com/oss/python/langgraph/overview  
18. BAAI BGE-M3 model card — https://huggingface.co/BAAI/bge-m3  
19. BAAI bge-reranker-v2-m3 model card — https://huggingface.co/BAAI/bge-reranker-v2-m3  
20. Ollama Qwen model library — https://ollama.com/library/qwen3.5  
21. Ultralytics licensing information — https://www.ultralytics.com/license  
22. AWS Amplify backend documentation — https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html  
23. Amazon ECS Fargate task definition differences — https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html  

---

**SYNVISTA**  
*One explainable picture from many imperfect sensors.*

*This README documents the proposed research and engineering baseline. Implementation status, dataset permissions, model licences, calibration validity and measured performance must be updated as experiments are completed.*
