# ExamDoc — Qwen2.5-VL Robustness Evaluation

Research project at **Astana IT University**. We evaluate the robustness of Qwen2.5-VL-3B-Instruct when describing photographed educational documents, comparing internal representation changes, semantic distance and factual description quality.

## Start here

- [Main research notebook](ExamDoc_Analysis.ipynb): complete consolidated analysis with executable statistical calculations and recorded outputs.
- [Results](results/): CSV tables and recorded scalar measurements.
- [Figures](figures/): original figures and visualizations.
- [Evidence guide](docs/EVIDENCE.md): data sources, table inventory and scope of reproducibility.
- [Requirements](requirements.txt): Python libraries used by the analysis.

The notebook is the primary entry point. It does not require a GPU, access to a model checkpoint or the original examination photographs.

## Research overview

The ExamDoc v0.5 dataset contains 188 educational document photographs. The study examines initial robustness, image-specific and universal conditions, direct parameter modification and a distinct LoRA adaptation experiment. The description task evaluates type, subject, layout and readability.

| Experiment | Photographs | Recorded responses |
|---|---:|---:|
| Preliminary robustness | 5 | 25 |
| Image-specific | 163 | 652 |
| Universal | 100 | 300 |
| Direct modification | 30 | 60 |
| LoRA adaptation | 30 | 60 |

These counts refer to trial records, not independent, unique images across all experiments.

## Main findings

- The image-specific comparisons showed greater internal and semantic changes relative to their noise controls.
- The universal comparison showed increased internal drift but did not show a significant semantic difference relative to the shuffled control.
- None of the five mean-drift correlations or 185 state-wise correlations survived the corresponding Holm correction.
- Direct modification changed 28 of 30 generated responses; LoRA changed 27 of 30. A textual change alone does not imply an incorrect response.
- In the 30-pair AI-assisted quality review, 15 responses degraded, five improved, seven showed mixed outcomes, and three were unchanged.

The qualitative review requires independent human validation. Results are limited to the studied model, dataset and task.

## Repository structure

```text
ExamDoc-Qwen-Research/
├── README.md
├── ExamDoc_Analysis.ipynb
├── requirements.txt
├── .gitignore
├── results/
├── figures/
└── docs/
    └── EVIDENCE.md
```

## Reproduce the analysis

The statistical analysis and visualizations run entirely from the included CSV evidence.

1. Download or clone this repository.
2. Use a Python environment with the dependencies in `requirements.txt` installed.
3. Open `ExamDoc_Analysis.ipynb` in Jupyter from the repository root (the directory containing `results/` and `figures/`).
4. Run the cells from top to bottom. The notebook also includes previously verified outputs for direct reading on GitHub.

Install the analysis dependencies:

```bash
python -m pip install -r requirements.txt
```

## Data, integrity and scope

The publicly shareable analysis package contains recorded scalar measurements, categorical assessment labels, aggregate results, and original result figures. It excludes raw exam photographs, original descriptions that could disclose exam content, model parameters/adapters, perturbation artifacts, and operational manipulation code. The underlying controlled experimental procedures are documented in the manuscript and archived separately for authorized review.

The complete 25-row initial pilot output has not yet been located; the reported design and related exploratory results are clearly separated in the notebook. This repository reproduces the analysis of available outcomes, not the original experimental interventions.

## Contributors and citation

Ayanat Rakhimdildinova and Said — Astana IT University. Manuscript and conference citation details should be updated after submission and acceptance. Do not treat the working draft as a published paper.

No public redistribution license is asserted until the authors and relevant data owners approve one.
