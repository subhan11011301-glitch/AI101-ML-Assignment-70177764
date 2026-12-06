# AI Use Disclosure

I used Antigravity AI coding assistant (Gemini 4 Hydrogen) for repository scaffolding, structuring and generating Python code for `A1_Breast_Cancer/A1_notebook.ipynb`, and formatting the IEEE two-column LaTeX report (`A1_Breast_Cancer/report/source/70177764_A1_Report.tex`).

The following parts were generated or substantially assisted by AI:
- Initial repository directory structure, `.gitignore`, `requirements.txt`, and dataset documentation templates.
- Cells 1–6 of `A1_Breast_Cancer/A1_notebook.ipynb` (reproducibility setup, dataset loading and label remapping, EDA correlation analysis, 5-fold stratified `GridSearchCV` pipelines, threshold sweep, correlation pruning check, and figure generation for `fig1_eda.png` and `fig2_results.png`).
- LaTeX typesetting and drafting of Sections 1–7 in `A1_Breast_Cancer/report/source/70177764_A1_Report.tex`.

I verified this content by executing all notebook cells end-to-end via `jupyter nbconvert`, visually inspecting `fig1_eda.png` and `fig2_results.png`, and cross-checking every metric in Tables 1–3 against the executed notebook outputs. All experiments, results, and analysis in this repository and report were produced and checked by me, and I take full responsibility for this work.
