# CAD PDF View Extraction {IDC-1}

Automated view extraction from CAD PDF drawings using vector analysis and a vision-language model.

## Abstract

Engineering drawings are often stored as PDFs, where details such as views, scale and units are readable by people but not available as structured data. This project automates their extraction and produces one JSON file per drawing.

Vector analysis reads the views, scale, sections and units directly from the PDF, while the Qwen3-VL-32B vision-language model identifies the isometric view and describes the part. A reconcile step selects one source for each field before the output is finalized.

Every run ends in a review: a spot-check for production batches, or a baseline check for validation runs.

## Workflow

```mermaid
flowchart TD
    A["<b>Place PDFs</b><br/>dataset/pdfs or a batch folder"] --> B["<b>Run the pipeline</b><br/>python main.py run"]
    B --> C["<b>Vector analysis</b><br/>views, scale, sections, units"]
    B --> D["<b>Qwen3-VL-32B</b><br/>iso view and part description"]
    C --> E["<b>Reconcile</b><br/>one source chosen per field"]
    D --> E
    E --> F["<b>Finalize</b><br/>one output JSON per drawing"]
    F --> G{"Ground truth?"}
    G -->|"no: production"| H["<b>Reviewer spot-check</b><br/>10 drawings or 5% of batch"]
    H --> I["<b>Deliver the batch</b><br/>JSONs and provenance.json"]
    G -->|"yes: validation"| J["<b>Evaluate</b><br/>summary.md, compare.html"]
    J --> K{"Meets baseline?"}
    K -->|"yes"| L["<b>Accept the change</b><br/>update the SOP baseline"]
    K -->|"no: fix and rerun"| B

    style F fill:#E6F1FB,stroke:#185FA5,stroke-width:2px,color:#042C53
```

## Tech stack

| Layer | Technology | Role |
|---|---|---|
| Language | Python | Runs the pipeline |
| PDF processing | Vector analysis | Extracts views, scale, sections and units |
| AI model | Qwen3-VL-32B | Identifies the iso view and describes the part |
| Output | JSON | One file per drawing, plus `provenance.json` |
| Evaluation | Markdown, HTML | `summary.md` and `compare.html` reports |

<!-- TODO: add the PDF library, the model serving method and the Python version. -->

## Usage

<!-- TODO: add installation and model setup steps. -->

1. Place the CAD PDFs in `dataset/pdfs` or a batch folder.
2. Run the pipeline:
3. Review the results as described below.

## Review process

**Production (no ground truth):** a reviewer spot-checks 10 drawings or 5% of the batch, then the batch is delivered.

**Validation (ground truth available):** results are evaluated against the baseline. If they meet it, the change is accepted and the SOP baseline is updated. If not, the issue is fixed and the pipeline is rerun.
