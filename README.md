# SYNVISTA
### Multi-Sensor Situational Awareness Platform

**One explainable picture from many imperfect sensors.**

SYNVISTA is a proposed software platform for bringing information from different sensors into one clear view. It is being designed to check sensor data, compare related observations, show missing or conflicting information, and keep the evidence behind each event available for human review.

The project is being developed by the DRISHTIFUSION team.

> **Project status:** Research and prototype development. The system is not yet complete, field-tested, or approved for operational use. Features described below are planned unless explicitly marked as implemented.

---

## The problem

Monitoring systems may use cameras, thermal sensors, radar, audio sensors and radio-frequency (RF) receivers. Each sensor provides a different kind of information and has its own limitations.

This can make it difficult to understand what is happening when:

- A camera image is unclear because of darkness, glare, blur or obstruction.
- Sensors record data at different times or use different coordinate systems.
- One sensor provides delayed, incomplete or poor-quality data.
- Two sensors give observations that do not agree.
- The same event creates repeated detections and alerts.

SYNVISTA aims to help with this problem by keeping the original observations, checking whether they can be compared, and showing how much evidence supports a combined event.

## What SYNVISTA aims to do

1. Read data from supported sensor sources.
2. Keep source information, capture timestamps and original references.
3. Check data format, freshness, quality and available calibration details.
4. Convert sensor outputs into a common observation format while keeping sensor-specific measurements.
5. Compare observations only when the available information supports the comparison.
6. Create event records with links to the observations behind them.
7. Show uncertainty, missing inputs and disagreements.
8. Let an authorised person review and record a decision.

SYNVISTA is a decision-support and evidence-review platform. It does not make operational decisions on behalf of an operator.

## V1 prototype scope

The first prototype is planned around **one selected recorded camera and mmWave radar sequence from the MMAUD dataset**. The selected sequence, timestamps, metadata and calibration information must be checked before any cross-sensor matching is attempted.

The first version is planned to include:

- Recorded-data loading and replay.
- A vision-processing module for camera frames.
- A radar data adapter for the fields available in the selected recording.
- A common observation format.
- Timestamp and metadata checks.
- Basic observation association where the evidence supports it.
- The first version of the Reliability & Evidence Intelligence Engine (REIE).
- An event view with source evidence and human review.

The first version does not require a physical radar or a complete sensor installation. It uses recorded research data for a repeatable software demonstration.

### Planned later extensions

Thermal, acoustic, RF and LiDAR inputs may be added later, one at a time, after their data formats, timing, calibration and test data have been checked. These are not part of the initial camera-plus-radar V1 scope.

## Architecture overview

```text
             RECORDED / AUTHORISED SENSOR DATA
          Camera        mmWave Radar       Other Sensors
             |                |            (Later)
             v                v
       +-------------+  +-------------+
       | Vision      |  | Radar Data  |
       | Processing  |  | Adapter     |
       +------+------+  +------+------+
              |                |
              +-------+--------+
                      |
                      v
          +---------------------------+
          | Ingestion and Validation  |
          | Source, Time, Format      |
          +-------------+-------------+
                        |
                        v
          +---------------------------+
          | Alignment and Association |
          | Compare only valid fields |
          +-------------+-------------+
                        |
                        v
          +---------------------------+
          | REIE                      |
          | ORS | CSAS | EEC | ORP    |
          +-------------+-------------+
                        |
                        v
          +---------------------------+
          | Event and Evidence Store  |
          | Observations, Sources,    |
          | Scores and Review History |
          +-------------+-------------+
                        |
                        v
          +---------------------------+
          | Operator Dashboard        |
          | Evidence, Conflicts,       |
          | Uncertainty and Review     |
          +---------------------------+
```

This is a logical view of the planned system. The implementation may change after the selected dataset and its available fields are inspected.

## Reliability & Evidence Intelligence Engine (REIE)

REIE is the main research focus of SYNVISTA. It keeps four different questions separate instead of combining them into one general confidence value.

| Measure | What it checks |
|---|---|
| **ORS – Observation Reliability Score** | How reliable is one observation, considering available quality, sensor health, freshness and calibration information? |
| **CSAS – Cross-Sensor Agreement Score** | How well do two observations match in time, space, class or motion, where those comparisons are valid? |
| **EEC – Event Evidence Confidence** | How complete and supportive is the evidence linked to an event? Until calibrated, this is an evidence-strength measure, not a probability. |
| **ORP – Operator Review Priority** | Which unresolved item should be reviewed first, and why? This is a review-queue priority, not a threat score. |

The scores will include the available-factor coverage and the reasons behind them. A missing value will not be treated as zero. Two models using the same source frame will not be counted as two independent sensor confirmations.

Weights, thresholds and calibration methods are research parameters. They must be tested on labelled data before performance claims are made.

## Technology under consideration

The following technologies are planned or under evaluation. Final choices may change after prototype testing.

| Area | Candidate technology | Intended use |
|---|---|---|
| Dashboard | Next.js, TypeScript | Operator interface and event review |
| Backend API | Python, FastAPI | Data loading, processing jobs and application APIs |
| Computer vision | PyTorch, YOLO-family model, OpenCV | Camera-frame processing |
| Radar processing | Python, NumPy, SciPy | Reading and processing dataset radar measurements |
| Database | PostgreSQL | Observations, events, scores and review records |
| Vector search | pgvector | Search over approved technical documents |
| Workflow | LangGraph | Coordinating application and assistant steps |
| Local language model | Ollama with a suitable Qwen model | Document-grounded explanations, subject to testing |
| Embeddings | BGE-M3 | Document search |
| Storage | Local storage / S3, as appropriate | Original media and approved documents |

These are candidate or recommended choices, not a statement that every component is already implemented.

## Role of the knowledge assistant

A future knowledge assistant may use Retrieval-Augmented Generation (RAG) to search approved technical documents, dataset guides, sensor manuals and project test reports.

It may help answer questions about a sensor's documented limitations or explain which stored observations support an event.

RAG will not detect objects, read radar measurements, calculate REIE scores or perform sensor fusion. Application data will be read from the backend; document-based answers will use retrieved sources and show references. The assistant must say when the available information is not enough.

## Data and validation plan

The first dataset being considered is **MMAUD**, which includes multiple sensor modalities and calibration resources. Only a manageable, documented sequence will be selected for the first experiment.

Other datasets have separate roles:

- **Svanström multi-sensor drone dataset:** candidate data for visible, infrared and audio model experiments. Synchronisation must be checked before cross-sensor claims.
- **DroneRF:** candidate data for a separate RF-processing experiment. RF data is not radar data and will not be treated as synchronised with unrelated recordings.

Before using any dataset, its version, source, licence, sequence details, timestamps, annotations and calibration files will be recorded. Dataset licence terms must be followed.

### Planned tests

The prototype will be tested with:

- Clear and degraded camera samples.
- Delayed or missing sensor records.
- Repeated observations and duplicate frames.
- Conflicting sensor observations.
- Missing or invalid timestamps and calibration information.
- Cases where the system should leave observations unassociated.

Planned measurements include precision, recall, false alerts on a defined test set, processing time, association errors, confidence calibration and evidence completeness. Results will be reported only after tests have been run.

## Safety and responsible use

SYNVISTA is intended as a sensing, evidence and decision-support research prototype.

- It does not control weapons or initiate engagements.
- It does not intercept, jam or neutralise objects.
- It does not make autonomous operational decisions.
- It does not assume access to classified or restricted data.
- Every source will be labelled as `LIVE`, `RECORDED` or `SIMULATED`.
- Simulated data will never be presented as live data.
- Locations will remain unknown when reliable coordinates are not available.
- Results are presented for review by an authorised human operator.

Any future field trial would require permission, security review, calibration and validation by the relevant authority.

## Current development status

SYNVISTA is at the research and prototype-planning stage.

The first engineering goal is to build one repeatable path:

**Dataset selection → camera and radar processing → validation → observation association → event record → evidence view.**

REIE scoring, the dashboard, knowledge assistant and additional sensor modules will be developed and tested in stages. No measured performance or field-deployment result is claimed at this stage.

## References

- [MMAUD project page](https://ntu-aris.github.io/MMAUD/)
- [MMAUD repository](https://github.com/ntu-aris/MMAUD)
- [Svanström multi-sensor drone detection dataset paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC8573135/)
- [Svanström dataset repository](https://github.com/DroneDetectionThesis/Drone-detection-dataset)
- [DroneRF dataset](https://data.mendeley.com/datasets/f4c2b4n755/1)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3)

---

**SYNVISTA**  
*One explainable picture from many imperfect sensors.*
