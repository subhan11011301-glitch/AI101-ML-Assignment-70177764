# AI101-ML-Assignment-70177764

Repository for the AI-101 Machine Learning assignment covering tasks **A1**, **B3**, and **C2**.

## Repository Structure

```text
.
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── figures/
│       └── source/
├── B3_Clothing_Reviews/
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── figures/
│       └── source/
└── C2_News_Summarisation/
    ├── data/
    │   └── README.md
    └── report/
        ├── figures/
        └── source/
```

## Tasks

- **A1 — Breast Cancer (`A1_Breast_Cancer/`)**: Tabular classification task.
- **B3 — Clothing Reviews (`B3_Clothing_Reviews/`)**: Review text / tabular modelling task.
- **C2 — News Summarisation (`C2_News_Summarisation/`)**: Abstractive/extractive text summarisation task.

## Environment Setup (Python 3.11)

```bash
python3.11 -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

## Data & Artifacts

Datasets and large model weights (`*.pt`, `*.h5`, `*.pkl`) are excluded from version control via `.gitignore`. Refer to each task's `data/README.md` for dataset placement instructions.

## AI Disclosure

See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for details on AI tool usage.
